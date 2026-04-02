# NextRegistry

OCI Distribution Spec v2 container registry with extract-on-push, content-addressable layer dedup, and triple-replicated self-healing storage. Push an image, mount an NFS overlay — one binary, zero pipeline.

## What It Does

```
Traditional pipeline:
  Build → push to registry → node pulls tarball → extract to layer dir → serve via NFS
  (4 copies, 3 network hops, minutes of latency)

NextRegistry:
  Build → push to NextRegistry (store blob + extract to VFS in one tee-stream pass) → serve
  (2 copies, 1 hop, instant overlay mount)
```

NextRegistry is a standalone OCI container registry that:

1. **Receives container images** via standard `podman push` / `docker push`
2. **Extracts layers on push** — streaming tee splits the upload into blob storage + extracted files simultaneously
3. **Serves layers over NFS** — extracted layer directories become overlay VFS lower layers, mountable instantly
4. **Deduplicates by digest** — 10 images sharing the same alpine base = 1 blob + 1 extracted dir
5. **Self-heals with dm-verity** — Merkle tree integrity verification on every read, corrupt blocks repaired from replicas
6. **Replicates across nodes** — majority quorum writes, local-first reads, automatic peer discovery

## Deployment Modes

NextRegistry supports two deployment modes depending on the environment:

### Mode 1: Standalone Registry Container (separate NFS server)

The registry runs as its own container alongside an existing NextNFS server. The registry handles image push/pull and layer extraction; NextNFS handles NFS serving. They share a volume for the layer cache.

```
┌──────────────────┐    ┌──────────────────┐
│  nextregistry    │    │  nextnfs         │
│  ├── OCI :5000   │    │  ├── NFS :2049   │
│  ├── REST :8080  │    │  └── REST :8080  │
│  └── Peer Sync   │    │                  │
└────────┬─────────┘    └────────┬─────────┘
         │   shared volume       │
         └───────┬───────────────┘
                 │
         /var/lib/nextregistry/
           blobs/  layers/  manifests/  upper/
```

Use this when:
- You already run NextNFS and want to add registry capability
- You want independent scaling of registry and NFS
- Bare metal / VM deployments

### Mode 2: Combined Pod (registry + NFS in one pod)

A single Kubernetes/OpenShift pod bundles both the registry and NFS server as sidecar containers sharing a local PVC. This is the recommended deployment for Kubernetes and Fedora Server.

```
┌─ Pod ──────────────────────────────────────────────┐
│  ┌──────────────────┐    ┌──────────────────┐      │
│  │  nextregistry    │    │  nextnfs         │      │
│  │  ├── OCI :5000   │    │  ├── NFS :2049   │      │
│  │  ├── REST :8080  │    │  └── (hostPort)  │      │
│  │  └── Peer Sync   │    │                  │      │
│  └────────┬─────────┘    └────────┬─────────┘      │
│           │   emptyDir / PVC      │                 │
│           └───────┬───────────────┘                 │
│                   │                                 │
│           /var/lib/nextregistry/                     │
│             blobs/  layers/  manifests/  upper/      │
└─────────────────────────────────────────────────────┘
```

Use this when:
- Deploying on Kubernetes / OpenShift / Fedora Server
- You want 1 pod per node with hostPort NFS (containers mount localhost:2049)
- StatefulSet with anti-affinity for triple replication

### Why Two Containers in a Pod?

Separation of concerns: the registry container handles HTTP/OCI protocol, image management, and peer replication. The NFS container handles NFSv4 protocol, overlay VFS, and file serving. They share the filesystem but have independent failure domains — a registry crash doesn't kill NFS mounts, and an NFS restart doesn't interrupt image pushes.

## Architecture

```
nextregistry container:
  ├── OCI Registry   (port 5000)  — receives and serves container images
  ├── REST API       (port 8080)  — management, stats, export lifecycle
  └── Peer Sync      (internal)   — replication, repair, bootstrap

nextnfs container (same pod or separate):
  ├── NFS Server     (port 2049)  — serves overlay exports to containers
  └── REST API       (port 8081)  — NFS management, quota, QoS
```

### Storage Layout

```
/var/lib/nextregistry/
  blobs/
    sha256/
      aaa...              ← compressed layer tarball (original push bytes)
      bbb...              ← compressed layer tarball
      ccc...              ← image config JSON

  layers/
    sha256-aaa.../        ← extracted files (content-addressable)
      diff/
        usr/bin/python3
        usr/lib/libpython3.so
      .verity/            ← dm-verity Merkle tree
        root_hash
        tree.bin
        manifest.json

  manifests/
    library/
      nginx/
        latest.json       ← OCI manifest
        latest.type        ← content type
    mycompany/
      myapp/
        v1.2.3.json

  upper/
    container-1/          ← per-container writable layer
    container-2/

  state/
    registry-state.json   ← tag→digest mappings, GC metadata
    nfs-state.json        ← NFS client state
```

### Why Both Blobs and Layers?

The OCI layer digest is the SHA-256 of the **compressed** tarball. You cannot reconstruct a byte-identical gzip stream from extracted files — different gzip headers, timestamps, and compression levels produce different output. Pulls must serve the original blob for digest verification to pass. So we store both:

- `blobs/` — original compressed tarballs for digest-correct pulls
- `layers/` — extracted files for overlay VFS

Both keyed by the same SHA-256 digest. Dedup is automatic.

## Core Flows

### Push: Tee-Stream Extract

```
Client: POST /v2/myapp/blobs/uploads/
Server: 202 Accepted, Location: /v2/myapp/blobs/uploads/<uuid>

Client: PATCH /v2/myapp/blobs/uploads/<uuid>
        Body: <gzipped tar layer data>

Server: Tee-streams through two pipelines simultaneously:
  Pipeline 1 (blob storage):
    Write compressed bytes to /blobs/sha256/<digest> (temp file)
    Compute SHA-256 of raw compressed stream

  Pipeline 2 (layer extraction):
    Gunzip the same stream
    Untar → write files to /layers/sha256-<digest>/diff/
    Build dm-verity Merkle tree as files are written

Client: PUT /v2/myapp/blobs/uploads/<uuid>?digest=sha256:<hex>
Server: Verify digest → rename temp blob → pin verity root hash → 201 Created

Dedup: If /blobs/sha256/<digest> already exists → return 201 immediately, zero I/O
```

### Pull: Serve Original Blob

```
Client: GET /v2/myapp/blobs/sha256:aaa...
Server: Stream /blobs/sha256/aaa... to client
        Digest-correct by construction (it's the original pushed bytes)
```

### Image → Overlay Export

```bash
POST /api/v1/exports/from-image
{
  "name": "nginx-pod-1",
  "image": "nginx:latest"
}

Response:
{
  "name": "nginx-pod-1",
  "lower": [
    "/var/lib/nextregistry/layers/sha256-aaa.../diff",
    "/var/lib/nextregistry/layers/sha256-bbb.../diff"
  ],
  "upper": "/var/lib/nextregistry/upper/nginx-pod-1",
  "nfs_path": "/nginx-pod-1",
  "verity": true
}
```

Resolves manifest → layers → creates overlay export. Caller doesn't need to know layer digests.

### Pull-Through Cache

```toml
[registry]
pull_through = true
upstream_registries = ["docker.io", "ghcr.io", "quay.io"]
```

First request for an upstream image fetches and extracts layers in one streaming pass. All subsequent uses (pulls or overlay exports) hit the local cache.

## OCI Distribution Spec v2 Endpoints

Full compliance with the [OCI Distribution Spec](https://github.com/opencontainers/distribution-spec):

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/v2/` | API version check |
| HEAD | `/v2/<name>/manifests/<ref>` | Check manifest existence |
| GET | `/v2/<name>/manifests/<ref>` | Fetch manifest |
| PUT | `/v2/<name>/manifests/<ref>` | Push manifest |
| DELETE | `/v2/<name>/manifests/<ref>` | Delete manifest |
| HEAD | `/v2/<name>/blobs/<digest>` | Check blob existence |
| GET | `/v2/<name>/blobs/<digest>` | Fetch blob |
| DELETE | `/v2/<name>/blobs/<digest>` | Delete blob |
| POST | `/v2/<name>/blobs/uploads/` | Start blob upload |
| PATCH | `/v2/<name>/blobs/uploads/<uuid>` | Upload chunk |
| PUT | `/v2/<name>/blobs/uploads/<uuid>?digest=...` | Complete upload + extract |
| POST | `/v2/<name>/blobs/uploads/?mount=<digest>&from=<repo>` | Cross-repo mount (no-op) |
| GET | `/v2/<name>/tags/list` | List tags |
| GET | `/v2/_catalog` | List repositories |

### Cross-Repo Mount

When pushing an image that shares layers with another image, the mount operation is a no-op — both blobs and layers are content-addressable by digest. No data movement, no copying.

## REST API

### Export Management

```bash
# Create overlay from image
POST /api/v1/exports/from-image
{"name": "my-container", "image": "myapp:latest"}

# List images
GET /api/v1/registry/images

# Show exports using an image
GET /api/v1/registry/images/myapp:latest/exports

# Check for upstream updates
GET /api/v1/registry/images/myapp:latest/check-update

# Refresh from upstream
POST /api/v1/registry/images/myapp:latest/refresh
```

### Garbage Collection

```bash
# Preview
POST /api/v1/registry/gc?dry_run=true

# Run GC
POST /api/v1/registry/gc
```

GC rules:
1. Layer is referenced if any manifest includes its digest
2. Layer is in-use if any active overlay export uses it
3. Blob and extracted layer deleted together (same lifecycle)
4. Eligible for GC: unreferenced AND not in-use AND older than grace period

## Triple Replication

### Why Three Copies

- Single copy: one hardware failure from data loss
- Two copies: can't determine which is correct when they disagree
- Three copies: quorum, self-healing, continued redundancy after repair

### Write Path: Fan-Out

```
Push → Primary receives blob
  → Store blob + extract layer locally (tee-stream)
  → Stream blob to Replica-2 (stores + extracts)
  → Stream blob to Replica-3 (stores + extracts)
  → 2-of-3 ack → return 201 to client
  → Third replica catches up asynchronously
```

| Replicas | Write Quorum | Tolerance |
|----------|-------------|-----------|
| 3 (default) | 2-of-3 | 1 node loss |
| 5 | 3-of-5 | 2 node loss |
| N (1-per-node) | (N/2)+1 | (N-1)/2 node loss |

### Read Path: Local-First + Verity Fallback

```
Read request → local replica
  → dm-verity check
    ├── PASS → serve
    └── FAIL → fetch from peer → verify peer's copy → serve
              → background: repair local copy
              → read-back and re-verify repaired block
                ├── PASS → repair confirmed
                └── FAIL → bad sector, mark unrepairable, future reads go to peer
```

The client never sees corruption. Reads transparently fall back to healthy replicas.

### Background Scrub

Periodic full-layer verification with cross-replica repair. Rate-limited to avoid I/O saturation.

```toml
[registry.replication]
scrub_enabled = true
scrub_interval_hours = 24
scrub_rate_limit_mbps = 100
```

### New Replica Bootstrap

New pods discover peers via DNS, pull full catalog, sync blobs + layers, join quorum. Progress tracked via REST API.

### Peer Discovery

Dynamic via headless service DNS (Kubernetes) or static peer list (bare metal). No hardcoded configuration — scales automatically with StatefulSet replicas.

## Deployment

### Kubernetes / OpenShift (Combined Pod)

StatefulSet with registry + NFS sidecar, required anti-affinity (1 pod per node), local PVCs, hostPort NFS.

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: nextregistry
  namespace: nextregistry-system
spec:
  replicas: 3
  serviceName: nextregistry
  podManagementPolicy: Parallel
  template:
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchLabels:
                app: nextregistry
            topologyKey: kubernetes.io/hostname
      containers:
      - name: registry
        image: ghcr.io/glennswest/nextregistry:latest
        ports:
        - containerPort: 5000
          name: registry
        - containerPort: 8080
          name: api
        volumeMounts:
        - name: data
          mountPath: /var/lib/nextregistry
      - name: nfs
        image: ghcr.io/glennswest/nextnfs:latest
        ports:
        - containerPort: 2049
          name: nfs
          hostPort: 2049        # containers on this node mount localhost
        volumeMounts:
        - name: data
          mountPath: /var/lib/nextregistry
  volumeClaimTemplates:
  - metadata:
      name: data
    spec:
      accessModes: [ReadWriteOnce]
      storageClassName: local-storage
      resources:
        requests:
          storage: 500Gi
```

```bash
# Deploy
kubectl apply -f deploy/statefulset.yaml

# Scale to match cluster
kubectl scale statefulset nextregistry -n nextregistry-system --replicas=10
```

### Standalone Registry (Separate NFS)

Run the registry container alongside an existing NextNFS instance, sharing a volume.

```bash
# Registry container
podman run -d \
  -p 5000:5000 -p 8080:8080 \
  -v /var/lib/nextregistry:/var/lib/nextregistry \
  ghcr.io/glennswest/nextregistry:latest

# NFS container (already running, add shared volume)
podman run -d \
  -p 2049:2049 \
  -v /var/lib/nextregistry:/var/lib/nextregistry \
  ghcr.io/glennswest/nextnfs:latest \
  --data-dir /var/lib/nextregistry
```

### Fedora Server / Bare Metal

Systemd units for both services:

```bash
# Install
dnf install nextregistry nextnfs

# Enable and start
systemctl enable --now nextregistry nextnfs
```

Both services share `/var/lib/nextregistry` and run as systemd units with watchdog support.

### Container (All-in-One, Development)

Single container with both registry and NFS for dev/testing:

```bash
podman run -d \
  -p 2049:2049 -p 5000:5000 -p 8080:8080 \
  -v /var/lib/nextregistry:/var/lib/nextregistry \
  ghcr.io/glennswest/nextregistry:latest --all-in-one
```

## Configuration

### Minimal

```toml
[server]
listen = "0.0.0.0:2049"
api_listen = "0.0.0.0:8080"

[registry]
enabled = true
listen = "0.0.0.0:5000"
```

### Full

```toml
[server]
listen = "0.0.0.0:2049"
api_listen = "0.0.0.0:8080"
data_dir = "/var/lib/nextregistry"

[registry]
enabled = true
listen = "0.0.0.0:5000"
tls_cert = "/etc/nextregistry/tls.crt"
tls_key = "/etc/nextregistry/tls.key"

# Pull-through cache
pull_through = true
upstream_registries = ["docker.io", "ghcr.io", "quay.io"]

# Authentication
[registry.auth]
mode = "basic"                    # none | basic | token
htpasswd_file = "/etc/nextregistry/htpasswd"

[registry.auth.policy]
anonymous_pull = true
push_requires_auth = true

# Replication
[registry.replication]
discovery = "dns"                  # dns | static
headless_service = "nextregistry.nextregistry-system.svc"
write_quorum = "majority"
read_repair = true

# Background scrub
scrub_enabled = true
scrub_interval_hours = 24
scrub_rate_limit_mbps = 100

# Garbage collection
[registry.gc]
enabled = true
interval_hours = 6
grace_period_hours = 24

# Verity
[verity]
enabled = true
algorithm = "sha256"

# Webhooks
[[registry.webhooks]]
url = "http://localhost:8082/api/v1/image-update"
events = ["push", "delete"]
```

## CLI

```bash
# Registry operations
nextregistry images                                    # list all images
nextregistry tags myapp                                # list tags
nextregistry inspect myapp:latest                      # manifest + layers
nextregistry delete myapp:v1.0.0                       # delete tag
nextregistry gc --dry-run                              # preview GC
nextregistry gc                                        # run GC

# Combined workflow
nextregistry pull docker.io/library/nginx:latest       # pull-through
nextregistry export --name web-1 --image nginx:latest  # create overlay
nextregistry export --name web-2 --image nginx:latest  # shares layers

# Replication
nextregistry replicate --to 192.168.1.102:5000         # push all to peer
nextregistry replicate --from 192.168.1.102:5000       # pull all from peer

# Server
nextregistry serve --config config.toml                # start server
```

## Monitoring

### Prometheus Metrics

```
# Registry
nextregistry_images_total
nextregistry_layers_total
nextregistry_blobs_bytes_total
nextregistry_dedup_savings_bytes

# Replication
nextregistry_replication_peers_up
nextregistry_replication_sync_lag_seconds{peer="..."}
nextregistry_replication_writes_quorum_met_total
nextregistry_replication_writes_degraded_total

# Repair
nextregistry_repair_blocks_repaired_total
nextregistry_repair_blocks_readback_failed_total
nextregistry_repair_blocks_unrecoverable_total
nextregistry_repair_scrub_duration_seconds

# NFS
nextregistry_nfs_exports_total
nextregistry_nfs_reads_total
nextregistry_nfs_writes_total
```

### Alert Rules

- **NextRegistryReplicaDown**: peer count below minimum for > 5m
- **NextRegistryUnrecoverableCorruption**: any block corrupt on all replicas (critical)
- **NextRegistryScrubOverdue**: scrub hasn't run in 48h
- **NextRegistryRepairRateHigh**: > 10 repairs/hour (disk degrading)

## Tech Stack

- **Language:** Rust (edition 2021)
- **HTTP:** axum 0.8
- **Async:** tokio
- **NFS:** NFSv4.0 (from nextnfs-server crate)
- **Overlay VFS:** OverlayFS with whiteout markers, copy-up on write
- **Integrity:** dm-verity SHA-256 Merkle trees
- **TLS:** rustls (no OpenSSL, fully static musl binary)
- **Build:** cargo, targets x86_64-unknown-linux-musl + aarch64-unknown-linux-musl

## Relationship to NextNFS

NextRegistry is a **separate project** that communicates with NextNFS via shared filesystem and REST API. In combined pod mode, they share a PVC. In standalone mode, they share a bind-mounted directory.

The registry does NOT embed the NFS server — they are independent binaries with independent lifecycles. NextNFS serves the overlay VFS; NextRegistry manages image storage, extraction, and replication.

```
nextregistry (this project)
  ├── OCI Distribution Spec v2 server
  ├── Tee-stream blob storage + layer extraction
  ├── dm-verity Merkle tree generation
  ├── Peer replication and self-healing
  ├── REST API for image→export lifecycle
  └── Communicates with NextNFS via:
      ├── Shared filesystem (layers/, upper/, blobs/)
      └── REST API (export creation, quota, stats)

nextnfs (separate project)
  ├── NFSv4.0 server
  ├── Overlay VFS (reads extracted layers)
  ├── VerifiedFS (dm-verity read-time verification)
  └── Export management, quota, QoS
```

## License

Apache-2.0
