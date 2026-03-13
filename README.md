# AKS Single-Node Gateway Example

This project deploys:
- Apache (`replicas: 2`)
- NGINX (`replicas: 2`)
- One gateway (NGINX reverse proxy) exposed through `LoadBalancer` public IP with HTTPS

No CPU requests/limits are configured, as requested.

## Files
- `k8s/namespace.yaml`
- `k8s/apache.yaml`
- `k8s/nginx.yaml`
- `k8s/gateway.yaml`

## TLS Secret (required for HTTPS)
Create a TLS secret named `gateway-tls` in namespace `web-gateway`.

```bash
kubectl create secret tls gateway-tls --namespace web-gateway --cert /path/to/fullchain.crt --key /path/to/privkey.key
```

If you don't have a CA-signed cert yet, you can use a temporary self-signed cert for testing.

## Deploy
```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/apache.yaml
kubectl apply -f k8s/nginx.yaml
kubectl apply -f k8s/gateway.yaml
```

## Verify
```bash
kubectl get pods -n web-gateway
kubectl get svc -n web-gateway
```

## Access
- Gateway root: `https://<PUBLIC_IP>/`
- Apache via gateway: `https://<PUBLIC_IP>/apache/`
- NGINX via gateway: `https://<PUBLIC_IP>/nginx/`

Get public IP:
```bash
kubectl get svc gateway -n web-gateway -o wide
```

The gateway service is `type: LoadBalancer`, so AKS creates and attaches an Azure Public IP automatically.

## Optional: Static Public IP in AKS
For production, create a static Public IP in Azure and bind it to the service via annotations and `loadBalancerIP`.
