# Prepare for k3s cluster

## Jumpbox
Use a jumpbox to manange yoour cluster. It limits trusted access to the cluster and centralizes control. I use Dietpi (vm) with matte desktop for a general use tool. After install job 
## 1. configure open-ssh 
Create rsa.pub which is used for K3sup (it requires the older pub key. you cannot use ed25519).

```
ssh-keygen -t rsa
```
then go ahead and copy

```
cat ~/.ssh/rsa.pub
```
I use github to store ssh keys by going to your profile/settings/keys...
you can reference github keys when installing ubuntu server!

## 2. kubectl
install kubectl tool on your jumpbox by installing snap installer
```
sudo apt update
sudo apt install snapd
```
then using snap install kubectl
```
sudo snap install kubectl --classic
```

## 3. helm
Helm is used as one of the deployment options for k3s cluster/

```
sudo snap install helm --classic
```


## 4. k3sup

— Install k3sup on your jumpbox

On your jumpbox or laptop (not on the nodes):
```
curl -sLS https://get.k3sup.dev | sh
sudo install k3sup /usr/local/bin/
```

Verify:
```
k3sup version
```
## Nodes

Overview

You’ll have:
	•	1 controller node (server) 10.0.0.15
	•	1+ worker nodes (agents) 10.0.0.6 10.0.0.7
	•	All nodes running Ubuntu 25.04
	•	Provisioned via SSH using k3sup

⸻

## Step 1 — Prep all nodes

On each node (controller + workers):
	1.	Update and install dependencies
```
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl openssh-server ufw nfs-common open-iscsi
sudo systemctl enable --now iscsid
```

Exactly — you’re on the right track 💡

For k3sup to work smoothly, the user you SSH into each node with needs sudo privileges without requiring a password.
Otherwise, the k3sup install or join command fails when it tries to run privileged setup tasks (like installing k3s binaries and configuring systemd).

⸻


### Give your user passwordless sudo

On each node (controller + workers), run:
```
sudo visudo
```
Then add this line at the end
```
bobo ALL=(ALL) NOPASSWD:ALL
```
Save and exit (Ctrl+O, Enter, Ctrl+X if using nano).



Try:
```
sudo whoami
```
If it prints root without asking for a password, you’re good.

⸻

3. Make sure SSH key access works

From your jumpbox or laptop:

ssh dietpi@10.0.0.10

You should log in without a password prompt.



## Step 3 — Install K3s Server (Controller)

On your jumpbox:

k3sup install \
  --ip 10.0.0.15 \
  --user bobo \
  --k3s-extra-args "--disable traefik"

After it completes, you’ll get:

✅ K3s cluster installed.
Kubeconfig written to ./kubeconfig

Then copy it to your local kube config:

mkdir -p ~/.kube
cp kubeconfig ~/.kube/config
export KUBECONFIG=~/.kube/config

Verify:
```
kubectl get nodes
```

## Step 4 — Join Worker Nodes

For each worker node, run from your jumpbox:

k3sup join \
  --ip 10.0.0.6 \
  --user bobo \
  --server-ip 10.0.0.15

Repeat for other worker nodes:

k3sup join \
  --ip 10.0.0.7 \
  --user bobo \
  --server-ip 10.0.0.15

After all are joined:
```
kubectl get nodes -o wide
```

You should see:
```

NAME    STATUS   ROLES                  AGE   VERSION   INTERNAL-IP
k3s1    Ready    control-plane,master   3m    v1.30.4
k3s2    Ready    <none>                 1m    v1.30.4
k3s3    Ready    <none>                 1m    v1.30.4
```

⸻

## Step 5 — Install MetalLB

MetalLB gives your LoadBalancer services real IPs on your LAN.
```
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.14.5/config/manifests/metallb-native.yaml
```
Then define your IP range (adjust to match your LAN):

```bash
cat <<EOF | kubectl apply -f -
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: default-pool
  namespace: metallb-system
spec:
  addresses:
  - 10.0.0.20-10.0.0.29
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: default
  namespace: metallb-system
EOF
```
Verify:
```
kubectl get pods -n metallb-system
```

⸻

## Step 6 — Install Longhorn



With open-iscsi and nfs-common already installed on all nodes:

```
kubectl apply -f https://raw.githubusercontent.com/longhorn/longhorn/v1.6.1/deploy/longhorn.yaml
```
Monitor until all pods are Running:
```
kubectl -n longhorn-system get pods -w
```
Then get the dashboard:
```
kubectl -n longhorn-system get svc longhorn-frontend
```
If it shows an EXTERNAL-IP (like 10.0.0.20), open:

http://10.0.0.20
