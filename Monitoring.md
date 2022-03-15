# Install Node Exporter

https://devopscube.com/monitor-linux-servers-prometheus-node-exporter/

## Setup Node Exporter Binary
1. Download the latest node exporter package. You should check the Prometheus downloads section for the latest version and update this command to get that package. ```bash
cd /tmp
curl -LO https://github.com/prometheus/node_exporter/releases/download/v0.18.1/node_exporter-0.18.1.linux-amd64.tar.gz
```

2. Unpack the tarball

tar -xvf node_exporter-0.18.1.linux-amd64.tar.gz
Step 3: Move the node export binary to /usr/local/bin

sudo mv node_exporter-0.18.1.linux-amd64/node_exporter /usr/local/bin/

# Install Kafka Exporter

# Install HAdoop Exporter