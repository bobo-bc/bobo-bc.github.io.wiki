 Setting Up a Jump Box with DietPi to Manage a K3s Cluster

A lightweight, automated control station for your Kubernetes homelab.

⸻

💡 Overview

In this guide, we’ll turn a DietPi system (on a Raspberry Pi, VM, or small PC) into a jump box — a central node to manage and automate your K3s cluster.

The jump box will:
	•	SSH into all cluster nodes
	•	Use k3sup to install and manage K3s
	•	Deploy workloads using kubectl and helm
	•	Optionally run ArgoCD or other GitOps tools later

⸻

🧰 Prerequisites
	•	A DietPi system installed and updated
	•	Password or SSH access to all K3s nodes (masters + workers)
	•	IP addresses or hostnames of your nodes
	•	Basic Linux shell familiarity

⸻

⚙️ Step 1 — Prepare the Jump Box

Update and install core tools
```
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl wget git sshpass
```
💡 DietPi comes minimal by default — we’re adding essentials for automation.

⸻

🔑 Step 2 — Configure SSH Access

The jump box must SSH into all cluster nodes without typing passwords.

Generate an SSH key (if you don’t have one)
```
ssh-keygen -t ed25519 -C "jumpbox"
```
Press Enter for defaults (no passphrase needed for automation).

Copy key to all nodes

Assume your nodes are:
	•	10.0.0.15 → master
	•	10.0.0.16, 10.0.0.17 → workers

Run:
```
for host in 10.0.0.15 10.0.0.16 10.0.0.17; do
  ssh-copy-id -i ~/.ssh/id_ed25519.pub debian@$host
done
```
Now test:
```
ssh debian@10.0.0.10 hostname
```
You should log in without a password.

⸻

🧠 Step 3 — Install Kubernetes Management Tools

Install kubectl
```
curl -LO "https://dl.k8s.io/release/$(curl -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -m 0755 kubectl /usr/local/bin/kubectl
kubectl version --client
```
🧩 For arm systems, replace amd64 with arm64.

⸻

Install Helm
```
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```
```
helm version
```

⸻

Install k3sup
```
curl -sLS https://get.k3sup.dev | sh
sudo mv k3sup /usr/local/bin/
k3sup version
```

⸻

🚀 Step 4 — Bootstrap the K3s Cluster

Use the jump box to install and configure your first K3s server.
```
k3sup install \
  --ip 10.0.0.10 \
  --user debian \
  --k3s-extra-args "--disable traefik" \
  --context k3s-homelab
```
This:
	•	SSHs into your master node
	•	Installs K3s
	•	Fetches kubeconfig to your jump box

Check connectivity:
```
export KUBECONFIG=./kubeconfig
kubectl get nodes
```

⸻

🧱 Step 5 — Add Worker Nodes

Join each worker:
```
for node in 10.0.0.21 10.0.0.22; do
  k3sup join \
    --ip $node \
    --user debian \
    --server-ip 10.0.0.10
done
```
Confirm:
```
kubectl get nodes -o wide
```

⸻

🧩 Step 6 — Configure the Jump Box for Daily Use

Move your kubeconfig for permanent access:
```
mkdir -p ~/.kube
mv kubeconfig ~/.kube/config
chmod 600 ~/.kube/config
```
Now you can use:
```
kubectl get pods -A
```
Optional quality-of-life:
```
sudo apt install -y jq bash-completion
source <(kubectl completion bash)
```

⸻

🪣 Step 7 — Optional: Deploy MetalLB and ArgoCD

Once your cluster is live, deploy MetalLB and ArgoCD for LoadBalancer and GitOps capabilities:

# Install MetalLB

```
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.14.5/config/manifests/metallb-native.yaml
kubectl -n metallb-system wait --for=condition=ready pod -l app=metallb --timeout=120s

cat <<EOF | kubectl apply -f -
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: local-pool
  namespace: metallb-system
spec:
  addresses:
  - 10.0.0.20-10.0.0.29
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: l2adv
  namespace: metallb-system
spec:
  ipAddressPools:
  - local-pool
EOF
```

# Install ArgoCD
```bash
kubectl create namespace argocd
```
```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```
```
kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "LoadBalancer"}}'
```

Check the assigned MetalLB IP:
```
kubectl get svc -n argocd argocd-server
```

## Install and Configure Tailscale

Tailscale will create a private, encrypted mesh network, allowing you to securely reach your homelab (and the jump box) from anywhere.

### Install Tailscale

```
curl -fsSL https://tailscale.com/install.sh | sh
```
Start and authenticate
```
sudo tailscale up
```
This command will print a login URL.
Open the link in your browser, authenticate with your Tailscale account, and approve the device.

Once connected, confirm your private VPN IP:
```
tailscale ip -4
```
Example output:
```
100.105.40.12
```
Your jump box is now reachable via this IP from any device in your Tailscale network.

💡 You can also use MagicDNS to give your jump box a friendly name, e.g. jumpbox.tailnet-name.ts.net.

Enable at boot
```
sudo systemctl enable tailscaled
sudo systemctl start tailscaled
```


⸻

🧭 Final Result

You now have:
	•	A lightweight DietPi jump box
	•	SSH key-based access to all cluster nodes
	•	K3s installed via k3sup
	•	Cluster manageable via kubectl and helm
	•	Ready for GitOps workflows with ArgoCD
-   Remotely accessible

⸻

🧩 Next Steps
	•	Install cert-manager and Ingress (Traefik or NGINX)
	•	Connect ArgoCD to your Git repositories
	•	Automate VM creation with Proxmox + Cloud-init
	•	Backup cluster configs with Velero
