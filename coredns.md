# resolving dns names
The problem

Your Sonarr and Prowlarr pods can reach public domains (via CoreDNS → upstream resolvers),
but when they try to resolve tv.smeyer.ca or other internal hostnames (handled by Pi-hole),
CoreDNS doesn’t know to query Pi-hole — it just forwards to the default /etc/resolv.conf servers, which might be 8.8.8.8 or Cloudflare.

Result: internal homelab domains fail to resolve.
⸻
start with installing vi editor on your jumpbox

```
sudo apt update
sudo apt install vim -y
```

⸻

Step 1: Check your current CoreDNS ConfigMap
```
kubectl -n kube-system get configmap coredns -o yaml
```
You’ll see something like:
```
apiVersion: v1
data:
  Corefile: |
    .:53 {
        errors
        health
        ready
        kubernetes cluster.local in-addr.arpa ip6.arpa {
           pods insecure
           fallthrough in-addr.arpa ip6.arpa
        }
        forward . /etc/resolv.conf
        cache 30
        loop
        reload
        loadbalance
    }
```

⸻

Step 2: Add a forward block for your local domain

Edit the ConfigMap:
```
kubectl -n kube-system edit configmap coredns
```
Modify the Corefile to look like this:
```
apiVersion: v1
data:
  Corefile: |
    .:53 {
        errors
        health
        ready
        kubernetes cluster.local in-addr.arpa ip6.arpa {
           pods insecure
           fallthrough in-addr.arpa ip6.arpa
        }

        # 👇 Forward local domain to Pi-hole
        forward smeyer.ca 10.0.0.10

        # 👇 Everything else goes to default upstreams
        forward . /etc/resolv.conf

        cache 30
        loop
        reload
        loadbalance
    }

🔧 Replace 10.0.0.10 with your Pi-hole’s IP.
```
⸻

Step 3: Apply and restart CoreDNS
```
kubectl -n kube-system rollout restart deployment coredns
```
Then verify:
```
kubectl -n kube-system get pods -l k8s-app=kube-dns
```
Wait for them to be Running.

⸻

Step 4: Test from within the cluster

Run a temporary pod to test resolution:
```
kubectl run -i --tty dns-test --image=busybox --restart=Never -- sh
```
Inside the pod:
```
nslookup tv.smeyer.ca
```
✅ Should resolve to your internal IP (from Pi-hole).
If not, check Pi-hole logs to confirm CoreDNS queries are reaching it.

⸻

🧩 Why this is safe
	•	You’re not touching CoreDNS’s cluster DNS logic (still resolves svc.cluster.local domains).
	•	You’re just adding a rule for one external domain.
	•	Everything else continues using the upstreams from /etc/resolv.conf.
