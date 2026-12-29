# Bookstore API on Kubernetes

A Flask REST API backed by MongoDB. I started this project as a university
assignment to deploy a containerized application on Kubernetes. It uses a
StatefulSet and persistent storage for the database, a Deployment for the API,
and Kubernetes Services for discovery.

For the extended version with a React console, monitoring and autoscaling, see [Bookstore Kubernetes Advanced](https://github.com/borhanibarbod/bookstore-kubernetes-advanced).

## Architecture

```mermaid
flowchart TD
    Client["Local HTTP client"] -->|"kubectl port-forward"| API["Flask Service"]
    API --> App["Flask + Gunicorn Deployment"]
    App --> DB["MongoDB Service"]
    DB --> Mongo["MongoDB StatefulSet"]
    Mongo --> PVC["PersistentVolumeClaim"]
    Secrets["Kubernetes Secret"] --> App
    Secrets --> Mongo
    Init["ConfigMap"] --> Mongo
```

The database initializes a catalog with a unique ISBN index and a separate
application user. A sample record is synthetic. The API and database stay
inside the cluster; the local client uses port forwarding. The API uses
bounded pagination, validates writes, and handles duplicate ISBNs.

## Run locally

Prerequisites: Docker with Linux containers, Python 3.12 or newer, and a
running single-node or multi-node **kind** Kubernetes cluster with a default
StorageClass. The Docker Desktop loading method was tested with a single-node
kind cluster on Windows and Kubernetes v1.36.1.

Clone the repository and run these commands from its root.

```bash
docker build --provenance=false -t bookstore:local .
```

On Docker Desktop with its kind cluster enabled:

```bash
python scripts/cluster_smoke.py --context docker-desktop --load desktop --keep
```

For a standalone kind installation:

```bash
kind create cluster --name bookstore-demo
python scripts/cluster_smoke.py --context kind-bookstore-demo --load kind --cluster bookstore-demo --keep
```

The script loads the local image, creates a fresh namespace with random
credentials, deploys MongoDB and Flask, runs the HTTP tests, and replaces the
MongoDB Pod to verify that its persistent data survives. It prints the
namespace, port-forward command, and location of a private demo token file.
Without `--keep`, the script removes its test namespace, including the
temporary data. The cluster itself is left running.

For a cluster where the image is already loaded, use `--load none`.

## Try the API

Run the port-forward command printed by the script in a separate terminal.
For example, replace `<namespace>` with your demo namespace:

```bash
kubectl --context docker-desktop -n <namespace> port-forward svc/flask-bookstore 8080:80
```

In another terminal:

```bash
curl http://127.0.0.1:8080/health
curl http://127.0.0.1:8080/books
```

Read operations are available inside the cluster. Create, update and delete
require the generated bearer token. This PowerShell example retrieves it from
the ignored local token file printed during setup.

```powershell
$Demo = Get-Content ".local/<namespace>.json" -Raw | ConvertFrom-Json
$Headers = @{ Authorization = "Bearer $($Demo.api_token)" }
$Book = @{ isbn = "9780000000002"; title = "Demo book"; price = 12.5 }

Invoke-RestMethod -Method Post -Uri "http://127.0.0.1:8080/books" -Headers $Headers -ContentType "application/json" -Body ($Book | ConvertTo-Json)
Invoke-RestMethod -Method Patch -Uri "http://127.0.0.1:8080/books/9780000000002" -Headers $Headers -ContentType "application/json" -Body '{"title":"Updated demo book"}'
Invoke-RestMethod -Method Get -Uri "http://127.0.0.1:8080/books/9780000000002"
Invoke-RestMethod -Method Delete -Uri "http://127.0.0.1:8080/books/9780000000002" -Headers $Headers
```

| Method | Route | Description |
| --- | --- | --- |
| GET | `/live` | Application liveness |
| GET | `/health` | Database connectivity / readiness |
| GET | `/books?limit=50&offset=0` | Paginated list |
| GET | `/books/{isbn}` | Retrieve a book |
| POST | `/books` | Create a book |
| PATCH | `/books/{isbn}` | Update fields (ISBN is immutable) |
| DELETE | `/books/{isbn}` | Delete a book |

A book requires a title and an ISBN-shaped identifier (10 or 13 characters;
checksum is not enforced). Optional fields are author, publisher, category,
year, price and page. The API returns 400 for invalid input, 401 for missing
or invalid write authorization, 404 for absent books, 409 for duplicate
ISBNs, 413 for oversized JSON and 503 for database errors.

## Tests

To run unit tests without a database on a local Python environment:

```bash
python -m pip install -r app/requirements.txt
cd app
python -m unittest discover -s ../tests -v
```

The same tests can run inside the Docker image with the tests directory
mounted at `/tests`. The cluster smoke test exercises real HTTP requests
against MongoDB and verifies data persistence after Pod replacement.
GitHub Actions builds the image, runs the unit tests, and provisions a
temporary kind cluster for the smoke test.

The core implementation was tested on Docker Desktop / Kubernetes 1.36.1: all 17 API unit tests and the real MongoDB CRUD and persistence smoke test passed. This snapshot retains that implementation with the verified image digests. The [GitHub Actions workflow](https://github.com/borhanibarbod/bookstore-kubernetes/actions/runs/52629003528) also completed successfully.

## Scope

This is a local development and deployment project. It uses a single MongoDB
instance and local persistent storage. There is no high availability, TLS
termination, backup automation, external ingress or production identity
provider. The bearer token is a simple local write control. For public
deployment, add TLS, network and identity controls, restricted secret
management, and backups. MongoDB's initialization runs only with a new
data directory. Rotating credentials on an existing database requires an
explicit database-side password change. Python dependencies are pinned by version. The Python base image and MongoDB
container image are pinned by digest; the MongoDB image was verified on Linux/amd64.

Remove the demo only when you no longer need its data:

```bash
kubectl --context docker-desktop -n <namespace> get pvc
kubectl --context docker-desktop delete namespace <namespace>
```

For standalone kind, substitute its context (for example, `kind-bookstore-demo`).
Deleting the namespace removes its local database storage under the default
local-path reclaim policy. Delete the corresponding ignored `.local` token file
when the demo is removed.

## License

[MIT](LICENSE). Third-party dependencies are subject to their respective licenses.
