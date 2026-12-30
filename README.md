# Forever: a MERN e-commerce store with a Jenkins → Docker → Kubernetes pipeline

A full-stack clothing store (React + Express + MongoDB, Stripe checkout) and the delivery pipeline built around it.
On every push, **Jenkins** deploys the store to a throwaway Docker Compose stack on EC2 and runs a containerised **Selenium**
suite against it. The HTML report is then e-mailed to whoever pushed. The same images also run on **Kubernetes**, with a
Secret for credentials and an autoscaler on the storefront.

![Storefront home page](docs/screenshots/home.jpg)

| Collection with filters | Product page | Admin panel |
|---|---|---|
| ![Collection page](docs/screenshots/collection.jpg) | ![Product page](docs/screenshots/product.jpg) | ![Admin login](docs/screenshots/admin_login.jpg) |

## What's in the repo

```
backend/            Express 5 API: users (JWT), products (multer uploads), cart, orders (cash on delivery + Stripe)
frontend/           Customer store: React + Vite + Tailwind
admin/              Admin panel: add / list / remove products, update order status
Dockerfile          Backend image (node:20-alpine)
Dockerfile.frontend Storefront image: Vite build served by nginx
docker-compose.yml          Local stack: MongoDB, API, store, admin
docker-compose-jenkins.yml  Separate CI stack (its own ports, network and volume)
Jenkinsfile         CI/CD pipeline
k8s/                Deployments, Services, PVC, HPA, Secret template
```

## CI/CD pipeline

```
 push ─▶ Jenkins ─┬─ 1. Clone application
                  ├─ 2. Deploy containers   docker compose up --build on EC2, new random credentials per build
                  ├─ 3. Clone test suite    github.com/allyyahmad/ecommerce-mern-tests
                  ├─ 4. Selenium tests      headless Chrome container on the stack's Docker network
                  ├─ 5. Verify deployment
                  └─ post: archive report.html and e-mail it to the commit author
```

Notable details in the [Jenkinsfile](Jenkinsfile):

- **No secrets in the job.** The deploy stage writes a `.env` with random MongoDB, JWT and admin passwords for each build
  (from `/dev/urandom`). The stack and its volume are torn down (`down -v`) before the next run.
- **EC2 address lookup through IMDSv2.** The job gets a session token, reads `public-ipv4`, and falls back to the host IP.
  The front-ends are then built against the right backend URL.
- **Tests run inside the stack's network.** The Selenium container reaches `jenkins_frontend`, `jenkins_admin` and
  `jenkins_backend` by container name, so no ports have to be opened for testing.
- **Feedback goes to the author.** The report is e-mailed to the address on the triggering commit. If there is none, the step
  is skipped.

The test suite lives in [ecommerce-mern-tests](https://github.com/allyyahmad/ecommerce-mern-tests). Its 17 cases cover page
rendering, navigation, search, the sign-up flow, protected routes, the cart, admin login and API health.

## Kubernetes

| Manifest | What it does |
|---|---|
| `web-deployment.yaml` + `web-hpa.yaml` | nginx storefront, 2–5 replicas, scales at 50 % CPU |
| `backend-deployment.yaml` | API with CPU requests/limits; credentials come from the `ecommerce-secrets` Secret |
| `mongo-deployment.yaml` + `mongo-pvc.yaml` | MongoDB 6 on a 2 GiB persistent volume; root user from the same Secret |
| `mongo-service.yaml` | ClusterIP, so the database is reachable only inside the cluster |
| `web-service.yaml`, `backend-service.yaml` | NodePorts 30081 (store) and 30082 (API) |

```bash
cp .env.example .env          # fill in real values
kubectl create secret generic ecommerce-secrets --from-env-file=.env
docker build -f Dockerfile.frontend --build-arg VITE_BACKEND_URL=http://<node-ip>:30082 -t <you>/ecommerce-frontend:v1 .
kubectl apply -f k8s/
```

## Run it locally

```bash
cp .env.example .env   # set the passwords, the JWT secret and a Stripe test key
docker compose up --build
```

| Service | URL |
|---|---|
| Store | http://localhost:5173 |
| Admin panel | http://localhost:5174 (log in with `ADMIN_EMAIL` / `ADMIN_PASSWORD` from `.env`) |
| API | http://localhost:3000 |

Compose will not start if a required secret is missing from `.env`.

## Security clean-up (2026)

- **Admin token.** The admin JWT used to carry the admin e-mail **and password** in its payload, which anyone holding the
  token can base64-decode. It now holds only `{ role: "admin", email }` and expires after one day. The middleware checks
  the role claim.
- **Credentials.** Database, JWT and admin credentials moved out of the Compose files, the Jenkinsfile and the manifests into
  `.env` and a Kubernetes Secret.
- **Login form and database exposure.** The admin login form is no longer pre-filled with credentials, and MongoDB is no
  longer exposed outside the cluster.

## Team

Built as a team project:

- **Ali Ahmad**: CI/CD (the Selenium stage, IMDSv2 lookup), the Kubernetes manifests and the 2026 security clean-up.
- **Farhat Abbas**: the application, the Docker setup and the first Jenkins pipeline.
- **Qasim Malik**.
