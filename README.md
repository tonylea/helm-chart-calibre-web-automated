# helm-chart-calibre-web-automated

Deploys [Calibre-Web-Automated](https://github.com/crocodilestick/Calibre-Web-Automated) (CWA), a self-hosted e-book library with automatic import, conversion and KOReader sync, from its official image.

The chart runs one replica:

- A Deployment that stops the old pod before starting the new one, since SQLite allows one server and the claims are `ReadWriteOnce`.
- Four PersistentVolumeClaims:
  - `<release>-config` at `/config`, for CWA's and Calibre-Web's SQLite databases and Calibre's config.
  - `<release>-library` at `/calibre-library`, for the Calibre library: the books and `metadata.db`.
  - `<release>-processed-books` at `/config/processed_books`, for the originals of every imported, converted and fixed book.
    CWA never prunes them, so this claim grows with everything imported.
  - `<release>-ingest` at `/cwa-book-ingest`, for books waiting to be imported; CWA deletes each one once it's in the library.
- An init container, when `settings` is given, that writes them into `cwa.db` with CWA's own code before every start.
- An init container, when `adminPassword.existingSecret` is given, that sets a user's password from that Secret before every start, with Calibre-Web's own `cps.py -s` option.
- Two more init containers, when `persistence.books.existingClaim` is given, that run after the password one:
  - One that turns on Calibre-Web's "Separate Book Files from Library" in `app.db`, with the books in `/books`, before every start.
    It creates `app.db` from the empty one CWA ships if there's none yet.
  - One that copies `metadata.db` from the library claim to `/books` before every start, so the books folder holds a recent copy of it.
    It does nothing on a first start or while the library has no books, so an empty new library never replaces a good copy, and a failed copy is logged without stopping CWA from starting.
- A CronJob with its own ServiceAccount, Role and RoleBinding, when `restart.schedule` is given, that runs `kubectl rollout restart` on the Deployment.
  The Role allows `get` and `patch` on that one Deployment only.
- A ClusterIP Service on 80, and an optional Gateway API `HTTPRoute` to it.
- A start-up and readiness probe on `/health`, which fails while `metadata.db` can't be opened, and a liveness probe on the port.

The image starts as root and drops to its `abc` user after chowning its folders.
CWA logs to stdout and exposes no Prometheus metrics, so the chart has no `ServiceMonitor` or dashboards.

## Values

| Value | Default |
| --- | --- |
| `image.repository` | `crocodilestick/calibre-web-automated` |
| `image.tag` | the chart's `appVersion` |
| `timezone` | `Etc/UTC` |
| `networkShareMode` | `false` |
| `resources` | requests `cpu: 100m`, `memory: 512Mi`; no limits |
| `settings` | none |
| `adminPassword.existingSecret` | none |
| `adminPassword.key` | `password` |
| `adminPassword.username` | `admin` |
| `persistence.config` | `size: 1Gi`, the cluster's default class |
| `persistence.library` | `size: 10Gi`, the cluster's default class |
| `persistence.processedBooks` | `size: 10Gi`, the cluster's default class |
| `persistence.ingest` | `size: 1Gi`, the cluster's default class |
| `persistence.processedBooks.existingClaim` | none |
| `persistence.processedBooks.subPath` | none |
| `persistence.books.existingClaim` | none |
| `restart.schedule` | none; never restarts |
| `restart.image.repository` | `registry.k8s.io/kubectl` |
| `restart.image.tag` | `v1.37.2` |
| `affinity` | none |
| `httpRoute.enabled` | `false` |
| `httpRoute.parentRefs` | none; required when enabled |
| `httpRoute.hostnames` | none |

Set `networkShareMode` when the claims are on a network share such as NFS or SMB: CWA then turns off SQLite's WAL, skips chown and polls for new files.

Each key in `settings` is a column of `cwa.db`'s `cwa_settings` table, as in [`cwa_schema.sql`](https://github.com/crocodilestick/Calibre-Web-Automated/blob/main/scripts/cwa_schema.sql).
An unknown key stops the pod from starting.
A setting given here is reset to its value at every start, so a change made to it in the web UI lasts only until the next restart.

Without `adminPassword.existingSecret`, passwords are left to the web UI, and a new install's login is `admin` with `admin123`.
With it, the password of `adminPassword.username` is set from the Secret's `adminPassword.key` at every start, so a change made in the web UI lasts only until the next restart.
The user must already exist; CWA creates `admin` on a first start.

With `persistence.processedBooks.existingClaim`, the chart creates no processed-books claim and mounts that one, or its `persistence.processedBooks.subPath`, instead.
`persistence.processedBooks.size` and `persistence.processedBooks.storageClassName` then don't apply.

With `persistence.books.existingClaim`, the book files are kept on that claim, for example an NFS one, while the SQLite databases stay on the chart's claims.
Leave `networkShareMode` `false` then, since the databases are still on block storage.
The library claim keeps the live `metadata.db`, which the claim at `/books` gets a copy of at every start.

Kept apart from `metadata.db` like this, CWA 4.0.8 can't save a newly imported book's KOReader checksum, and fills in the missing ones when it starts.
`restart.schedule`, a cron expression in `timezone`, restarts the Deployment so that happens regularly.

## Requirements

- A storage class for the claims, the cluster's default unless named.
- The Gateway API's `HTTPRoute` CRD, when `httpRoute.enabled` is set.

## Usage

```sh
helm repo add calibre-web-automated https://tonylea.github.io/helm-chart-calibre-web-automated
helm install calibre-web-automated calibre-web-automated/calibre-web-automated --values my-values.yaml
```

```yaml
timezone: Europe/London
settings:
  koreader_sync_enabled: true
persistence:
  library:
    size: 20Gi
```

Book files on an existing claim, with a restart every night:

```yaml
persistence:
  books:
    existingClaim: my-books
restart:
  schedule: "0 4 * * *"
```

## Development

Pull requests run:

- `helm lint --strict`, and the rendered chart checked by kubeconform against Kubernetes 1.37.
- helm-unittest's tests in `tests/`.
- An install and upgrade with chart-testing in a kind cluster, with the values in `ci/kind-values.yaml`.

Commits follow Conventional Commits.
Releases are versioned and tagged automatically from `main`, and published to the Helm repository on this repo's GitHub Pages.
