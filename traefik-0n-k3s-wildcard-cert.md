Setting up Traefik with Wildcard TLS and HTTP to HTTPS Redirect on K3s with MetalLB

This guide assumes you already have a wildcard certificate (*.lan) issued by cert-manager, stored as a secret named wildcard-lan-tls in your cluster.

 

1. Add the Traefik Helm repository

 

helm repo add traefik https://traefik.github.io/charts
helm repo update
 

 

2. Create the Traefik namespace

 

kubectl create namespace traefik
 

 

 

3. Prepare traefik-values.yaml for Helm install

This configuration exposes Traefik via MetalLB on IP 10.0.0.20 with HTTP and HTTPS enabled, uses your wildcard TLS cert, and enables the dashboard and metrics.

ports:
  web:
    port: 80
    expose:
      default: true
    nodePort: 30080

  websecure:
    port: 443
    expose:
      default: true
    nodePort: 30443

service:
  enabled: true
  type: LoadBalancer
  spec:
    loadBalancerIP: 10.0.0.20
  ports:
    - name: web
      port: 80
      nodePort: 30080
      protocol: TCP
      targetPort: web
    - name: websecure
      port: 443
      nodePort: 30443
      protocol: TCP
      targetPort: websecure

additionalArguments:
  - "--api.dashboard=true"
  - "--entrypoints.web.forwardedHeaders.insecure=true"
  - "--entrypoints.websecure.http.tls=true"
  - "--entrypoints.websecure.http.tls.certResolver=default"  # If you use cert-managerâ€™s cert resolver
  - "--api.insecure=false"

tls:
  stores:
    default:
      defaultCertificate:
        secretName: wildcard-lan-tls  # Your wildcard certificate secret

ingressRoute:
  dashboard:
    enabled: true

metrics:
  prometheus:
    enabled: true
 

 

4. Install Traefik via Helm

 

helm install traefik traefik/traefik \
  --namespace traefik \
  --values traefik-values.yaml
 

 

5. Create the Traefik dashboard IngressRoute (HTTPS)

Save this as traefik-dashboard.yaml:

apiVersion: traefik.io/v1alpha1
kind: IngressRoute
metadata:
  name: traefik-dashboard
  namespace: traefik
spec:
  entryPoints:
    - websecure
  routes:
    - match: PathPrefix(`/`) || PathPrefix(`/api`)
      kind: Rule
      services:
        - name: api@internal
          kind: TraefikService
  tls:
    secretName: wildcard-lan-tls
 

Apply it:

kubectl apply -f traefik-dashboard.yaml
 

 

6. Create middleware to redirect HTTP to HTTPS

Save as redirect-middleware.yaml:

apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: redirect-to-https
  namespace: traefik
spec:
  redirectScheme:
    scheme: https
    permanent: true
 

Apply it:

kubectl apply -f redirect-middleware.yaml
 

 

7. Create an HTTP IngressRoute that uses the redirect middleware

Save as traefik-dashboard-redirect.yaml:

apiVersion: traefik.io/v1alpha1
kind: IngressRoute
metadata:
  name: traefik-dashboard-redirect
  namespace: traefik
spec:
  entryPoints:
    - web
  routes:
    - match: PathPrefix(`/`) || PathPrefix(`/api`)
      kind: Rule
      middlewares:
        - name: redirect-to-https
      services:
        - name: api@internal
          kind: TraefikService
 

Apply it:

kubectl apply -f traefik-dashboard-redirect.yaml
 

 

8. Test it!

Visit:

http://traefik.lan/ â€” should redirect to HTTPS automatically

https://traefik.lan/ â€” should show the Traefik dashboard securely

 

Make sure your DNS or /etc/hosts maps traefik.lan to 10.0.0.20.
