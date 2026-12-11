# Certificate installation for local services (Docker containers) on k3s

## Prerequisites

- Create a local `.env` file containing your environment-specific configuration.

Example `.env`:

```dotenv
DOMAIN=your-domain.org
```

Load the environment variables before running deployment commands:

```bash
set -a
source ../.env
set +a
```

## 1. Create a wildcard certificate

```bash
envsubst '${DOMAIN}' \
  < wildcard-certificate.yaml \
  | kubectl apply -f -
```

## 2. Create a ingress routes for selected containers

- home-assitant

```bash
envsubst '${DOMAIN}' \
  < home-assistant.yaml \
  | kubectl apply -f -
```

- openspeedtest

```bash
envsubst '${DOMAIN}' \
  < speedtest.yaml \
  | kubectl apply -f -
```

- jenkins

```bash
envsubst '${DOMAIN}' \
  < jenkins.yaml \
  | kubectl apply -f -
```
