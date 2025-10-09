# kind-cilium

This repo contains documentation and YAML files to setup and test a kind kubernetes cluster with Cilium deployed in non kube-proxy configuration.
It is configured this way so our infra is alike what is used in VITI.
This repo will be focused on the GatewayAPI/Ingress side of things and will show examples using Cilium and Nginx.


## Products used

1. **Kind** - To create the cluster
2. **Cilium** - Used as the CNI (Same product as VITI)
3. **MetalLB** - Used for LoadBalancer Services (Same product as VITI)
4. **Kubectl** - Used to update the kubernetes API
5. **Helm** - Used to template values for Cilium


## External documentation

- [Cilium installation with Kind](https://docs.cilium.io/en/stable/installation/kind/)
- [Kind cluster with Cilium and no kube-proxy](https://medium.com/@charled.breteche/kind-cluster-with-cilium-and-no-kube-proxy-c6f4d84b5a9d)
- [MetalLB](https://medium.com/groupon-eng/loadbalancer-services-using-kubernetes-in-docker-kind-694b4207575d)

## Learn more

- [Cilium Enterprise](https://cilium.io/enterprise/)


## Why run kind in a linux VM?

- [Load balancer on Kind macOS discussion](https://www.reddit.com/r/kubernetes/comments/y6kt00/load_balancer_on_kind_macos/)
- [Cilium kube-proxy free networking](https://docs.cilium.io/en/stable/network/kubernetes/kubeproxy-free/)
- [Exposing Kubernetes deployment on Kind macOS](https://stackoverflow.com/questions/77385016/how-to-correctly-expose-a-kubernetes-deployment-running-locally-in-kind-on-macos)
- [Kind LoadBalancer support issue](https://github.com/kubernetes-sigs/kind/issues/99)

## How to run kind in a linux VM?

### Install dependencies

1. **Docker** - Install Docker: [Install Docker Engine](https://docs.docker.com/engine/install/)
    ```bash
    for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do sudo apt-get remove $pkg; done
    # Add Docker's official GPG key:
    sudo apt-get update
    sudo apt-get install ca-certificates curl
    sudo install -m 0755 -d /etc/apt/keyrings
    sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
    sudo chmod a+r /etc/apt/keyrings/docker.asc

    # Add the repository to Apt sources:
    echo \
    "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
    $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | \
    sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
    sudo apt-get update
    sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
2. **kubectl** - Install kubectl: [Kubernetes Docs](https://kubernetes.io/docs/tasks/tools/install-kubectl/)
    ```bash
    sudo apt-get update
    # apt-transport-https may be a dummy package; if so, you can skip that package
    sudo apt-get install -y apt-transport-https ca-certificates curl gnupg
    # If the folder `/etc/apt/keyrings` does not exist, it should be created before the curl command, read the note below.
    # sudo mkdir -p -m 755 /etc/apt/keyrings
    curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.34/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
    sudo chmod 644 /etc/apt/keyrings/kubernetes-apt-keyring.gpg # allow unprivileged APT programs to read this keyring
    # This overwrites any existing configuration in /etc/apt/sources.list.d/kubernetes.list
    echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.34/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
    sudo chmod 644 /etc/apt/sources.list.d/kubernetes.list   # helps tools such as command-not-found to work correctly
    sudo apt-get update
    sudo apt-get install -y kubectl
    ```
3. **Helm** - Install helm: [Installing Helm](https://helm.sh/docs/intro/install/)
    ```bash
    sudo apt-get install curl gpg apt-transport-https --yes
    curl -fsSL https://packages.buildkite.com/helm-linux/helm-debian/gpgkey | gpg --dearmor | sudo tee /usr/share/keyrings/helm.gpg > /dev/null
    echo "deb [signed-by=/usr/share/keyrings/helm.gpg] https://packages.buildkite.com/helm-linux/helm-debian/any/ any main" | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list
    sudo apt-get update
    sudo apt-get install helm
    ```
4. **Kind** - Install kind: [Installation and Usage](https://kind.sigs.k8s.io/#installation-and-usage)
    ```bash
    # For AMD64 / x86_64
    [ $(uname -m) = x86_64 ] && curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.30.0/kind-linux-amd64
    # For ARM64
    [ $(uname -m) = aarch64 ] && curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.30.0/kind-linux-arm64
    chmod +x ./kind
    sudo mv ./kind /usr/local/bin/kind
    ```
5. **Cilium CLI**:
    ```bash
    CILIUM_CLI_VERSION=$(curl -s https://raw.githubusercontent.com/cilium/cilium-cli/main/stable.txt)
    CLI_ARCH=amd64
    if [ "$(uname -m)" = "aarch64" ]; then CLI_ARCH=arm64; fi
    curl -L --fail --remote-name-all https://github.com/cilium/cilium-cli/releases/download/${CILIUM_CLI_VERSION}/cilium-linux-${CLI_ARCH}.tar.gz{,.sha256sum}
    sha256sum --check cilium-linux-${CLI_ARCH}.tar.gz.sha256sum
    sudo tar xzvfC cilium-linux-${CLI_ARCH}.tar.gz /usr/local/bin
    rm cilium-linux-${CLI_ARCH}.tar.gz{,.sha256sum}
    ```


### Setup cluster

```bash
kind create cluster --config cluster-config.yaml
```

### Install GatewayAPI CRDs
```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v1.2.0/config/crd/standard/gateway.networking.k8s.io_gatewayclasses.yaml

kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v1.2.0/config/crd/standard/gateway.networking.k8s.io_gateways.yaml

kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v1.2.0/config/crd/standard/gateway.networking.k8s.io_httproutes.yaml

kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v1.2.0/config/crd/standard/gateway.networking.k8s.io_referencegrants.yaml

kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v1.2.0/config/crd/standard/gateway.networking.k8s.io_grpcroutes.yaml

kubectl apply -f https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v1.2.0/config/crd/experimental/gateway.networking.k8s.io_tlsroutes.yaml
```

### Install the Cilium CNI

1. Add helm repo and pull cilium image
```bash
helm repo add cilium https://helm.cilium.io/
docker pull quay.io/cilium/cilium:v1.18.2
```
2. Load cilium image in cluster nodes - notice --name being used to specify our kind cluster name
```bash
kind load docker-image quay.io/cilium/cilium:v1.18.2 --name t-cilium-001
``` 
3. Install cilium using helm with the specified config
```bash
helm install cilium cilium/cilium --namespace=kube-system --version 1.18.2 -f cilium-helm-config.yaml
```

4. Verify the installation
    
```bash
cilium status --wait
```

Troubles? See https://docs.cilium.io/en/stable/installation/kind/#troubleshooting

### Install MetalLB
```bash
kubectl apply -f ./metallb/namespace.yaml
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.12.1/manifests/metallb.yaml
kubectl get pods -n metallb-system --watch
```

```bash
docker network inspect -f '{{.IPAM.Config}}' kind
```
Putt subnettet inn i metallb/configmap.yaml

```bash
kubectl apply -f ./metallb/configmap.yaml
```

### Create Gateways and HTTPRoute

```bash
kubectl apply -f ./gateways/
```

```bash
#Verifiser at "Programmed" blir "True"
kubectl get gateways
```


Verifiser at det ble laget en LoadBalancer IP og at MetalLB ga den en IP
```bash
kubectl get svc
```

TMP: endre node-port svc til en port vi har forwardet:
kubectl edit svc cilium-gateway-test-web

sett inn 31883 på nodePort og lagre

Verifiser at tjenesten fungerer:
```bash
curl localhost 31883
```
