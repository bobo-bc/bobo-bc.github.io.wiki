

1️⃣ Create a namespace for ArgoCD
```
kubectl create namespace argocd
```

⸻

2️⃣ Add the Argo Helm repo
```
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
```

⸻

3️⃣ Install ArgoCD via Helm with a LoadBalancer service

Here’s the key part — you’ll override the default service type for the ArgoCD server to LoadBalancer so MetalLB can assign it an IP.
```
helm install argocd argo/argo-cd \
  --namespace argocd \
  --set server.service.type=LoadBalancer \
  --set server.service.annotations."metallb\.universe\.tf/address-pool"=default
```
💡 You can replace "default" with your specific MetalLB pool name if you have multiple.

⸻

4️⃣ Verify the deployment
```
kubectl get pods -n argocd
kubectl get svc -n argocd
```
You should see something like:
```
NAME                 TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)                      AGE
argocd-server        LoadBalancer   10.43.110.241   10.0.0.25     80:32191/TCP,443:32209/TCP   2m
```
That 10.0.0.25 address was assigned by MetalLB 🎉

⸻

5️⃣ Access the ArgoCD dashboard

Open in your browser:

https://10.0.0.25

You’ll get a self-signed certificate warning — that’s normal.

⸻

6️⃣ Get the admin password

The default user is admin. To get the password:
```
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```
Then log in at:

https://10.0.0.25
