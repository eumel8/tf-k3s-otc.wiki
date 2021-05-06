Setup to run external cloud provider

extend:
/etc/systemd/system/k3s.service
```
ExecStart=/usr/local/bin/k3s \
    server \
        '--datastore-endpoint=mysql://root:xxxxxx@tcp(10.1.0.72:3306)/k3s' \
        --disable traefik \
        --disable-cloud-controller \
        --no-deploy servicelb \
        --kubelet-arg="cloud-provider=external" \
```

restart service

```
systemctl daemon-reload
systemctl restart k3s.service
```

create a values.yaml with your credentials

```
cloudConfig:
  global:
    auth-url: https://iam.eu-de.otc.t-systems.com:443/v3
    domain-name: OTC-XXX # your otc tenant
    password: xxxxx
    region: eu-de
    tenant-name: eu-de
    username: xxxxx
  loadBalancer:
    create-monitor: true
    floating-network-id: 0a2228f2-7f8a-45f1-8e09-9039e1d09975
    subnet-id: xxxx # subnet-id where your k3s lives (this is really subnet-id, not network-id)
    use-octavia: false
    lb-provider: vlb
controllerExtraArgs: |
  - --v=2
  - --cluster-name=tf-k3s-test # your cluster name to name the elb, i.e.
global:
  systemDefaultRegistry: mtr.external.otc.telekomcloud.com
nodeSelector:
  node-role.kubernetes.io/master: "true"
image:
  repository: mtr.external.otc.telekomcloud.com/mcsps/openstack-cloud-controller-manager
  tag: v1.21-otc-1
loadbalancerService:
  enabled: false
secret:
  create: true
serviceMonitor:
  enabled: true
```

deploy the OpenStack Cloud Controller Manager

```
helm repo add occm https://kubernetes.github.io/cloud-provider-openstack
helm -n kube-system upgrade -i openstack-cloud-controller-manager -f values.yaml occm/openstack-cloud-controller-manager
```

deploy an External LoadBalancer service with OTC ELB backend:

openstack-lb.yaml
```
apiVersion: v1
kind: Service
metadata:
  annotations:
    service.beta.kubernetes.io/openstack-internal-load-balancer: "false"
  labels:
    app: openstack-lb
  name: openstack-lb
spec:
  externalTrafficPolicy: Local
  ports:
  - name: http
    port: 80
    protocol: TCP
    targetPort: 80
  - name: https
    port: 443
    protocol: TCP
    targetPort: 443
  selector:
    app: nginx-ingress-nginx-ingress # label of your Ingress Controller
  sessionAffinity: None
  type: LoadBalancer
```

```
kubectl -n kube-system apply -f openstack-lb.yaml
```

**hint**: this needs an additional worker node on the cluster. Grab a new VM, the token from the master node (`/var/lib/rancher/k3s/server/token`) and join the K3S cluster:

```
curl -sfL https://get.k3s.io | INSTALL_K3S_CHANNEL=v1.21.0+k3s1 K3S_URL=https://10.1.0.62:6443 K3S_TOKEN=K102c791c61e01ff07408c50298aff5ed47428decdca1b85e26f41b2bfbe2c80cfd::server:098d4cebe3a4fed7660eafc56923f172 sh -
```