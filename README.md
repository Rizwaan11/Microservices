# GitTix: ticketing microservices

A ticket marketplace built as a set of small services. Users sign up, list
tickets for sale, reserve a ticket as an order, and pay for it with Stripe.
An unpaid order expires after a short time and the ticket is released again.

## Services

| Folder | What it does | Built with |
|---|---|---|
| `auth` | Sign up, sign in, sign out, current user | Express, MongoDB, JWT in a cookie |
| `tickets` | Create, read and update tickets | Express, MongoDB, NATS |
| `orders` | Reserve tickets and track order status | Express, MongoDB, NATS |
| `payments` | Charge orders through Stripe | Express, MongoDB, NATS, Stripe |
| `expiration` | Expire unpaid orders after a delay | Bull, Redis, NATS |
| `client` | Server-rendered web interface | Next.js, React |
| `common` | Shared errors, middlewares and event types | npm package |
| `infra/k8s` | Kubernetes manifests for everything above | YAML |

The services talk to each other with events over NATS Streaming. Each service
that stores data has its own MongoDB. Traffic enters through an ingress-nginx
gateway, which sends `/api/users` to auth, `/api/tickets` to tickets,
`/api/orders` to orders, `/api/payments` to payments and everything else to the
client.

## Shared package

`common` is published to npm as `@rizwanalibuilds/ticketing-common`. The
backend services install it like any other dependency. To change it, edit
`common/`, bump the version in `common/package.json`, run `npm run build` and
`npm publish`, then update the version in the services.

## Run it locally

You need Docker Desktop with Kubernetes turned on, Skaffold, and the
ingress-nginx controller installed in the cluster.

1. Add `127.0.0.1 ticketing.dev` to your hosts file.
2. Create the secrets the services read:

```bash
kubectl create secret generic jwt-secret --from-literal=JWT_KEY=<any value>
kubectl create secret generic stripe-secret --from-literal=STRIPE_KEY=<your Stripe test secret key>
kubectl create secret generic stripe-publishable --from-literal=STRIPE_PUBLISHABLE_KEY=<your Stripe test publishable key>
```

The Stripe keys are only needed for payments. Test keys from a free Stripe
account work. Never commit real keys.

3. Start everything:

```bash
skaffold dev
```

4. Open https://ticketing.dev. The local certificate is self-signed, so the
browser will warn you once.

## Tests

Each backend service has Jest tests that use an in-memory MongoDB:

```bash
cd auth
npm ci
npx jest --no-cache --watchAll=false
```

The one payments test that talks to Stripe runs only if `STRIPE_KEY` is set to
a Stripe test key in your environment. Otherwise it is skipped.

## CI/CD

Workflows live in `.github/workflows`:

- `tests.yml` runs every service's tests on pull requests and on pushes to `main`.
- `build-push.yml` builds the six images and pushes them to Docker Hub as
  `rizwan181/<service>` when `main` changes. It needs two repository secrets,
  `DOCKER_USERNAME` and `DOCKER_PASSWORD` (a Docker Hub access token).
- `deploy.yml` is a disabled placeholder for deploying to a cluster. Hosting has
  not been chosen yet.
