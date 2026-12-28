
```shell
mkdir -p /data/middleware && cd /data/middleware
mv /tmp/prometheus-3.7.2.linux-amd64.tar.gz /data/middleware && tar -zxv -f prometheus-3.7.2.linux-amd64.tar.gz
ln -s prometheus-3.7.2.linux-amd64 prometheus
mkdir /data/middleware/prometheus/data
```

```shell
useradd --no-create-home --shell /bin/false prometheus
chown -R prometheus:prometheus /data/middleware/prometheus*
touch /etc/systemd/system/prometheus.service
```

`/etc/systemd/system/prometheus.service`

```shell
[Unit]
Description=Prometheus Monitoring System
Wants=network-online.target
After=network-online.target

[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/data/middleware/prometheus/prometheus \
  --config.file=/data/middleware/prometheus/prometheus.yml \
  --storage.tsdb.path=/data/middleware/prometheus/data \
  --web.listen-address=:9090 \
  --web.enable-lifecycle

Restart=on-failure

[Install]
WantedBy=multi-user.target
```

```shell
systemctl daemon-reload && systemctl enable prometheus
```

```shell
systemctl start prometheus
journalctl -u prometheus -xe
```

