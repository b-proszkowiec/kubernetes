# Gateway API with traefik configuration on k3s

## Prerequisites

- Install `kubectl`, Helm 3+, and `envsubst`.
- Create a local `.env` file containing following configuration:

```dotenv
DOMAIN=your-domain.net.org
ACME_EMAIL=your-email@example.com
CF_API_TOKEN=your-api-token
```

Load the environment variables before running deployment commands:

```bash
set -a
source ../.env
set +a
```

## 1. Install gateway API CRDs

```bash
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.7.0/standard-install.yaml
```

## 2. Apply the Gatewa API class

```bash
kubectl apply -f gatewayclass.yaml
```

## 3. Create the certificate and gateway

Apply the certificate and Gateway API manifests:

```bash
envsubst '${DOMAIN}' < common-certificate.yaml | kubectl apply -f -

kubectl apply -f gateway.yaml
```

## 4. Configure Traefik

```bash
helm upgrade traefik traefik/traefik \
  --namespace kube-system \
  --values traefik-values.yaml
```
