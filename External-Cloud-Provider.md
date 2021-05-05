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
