# 🔍 Monitor Linux Server using Prometheus Node Exporter

## 📘 Introduction
Monitoring a Linux server is essential for ensuring system health and performance. Prometheus Node Exporter is a powerful tool that collects hardware and operating system metrics, providing deep insights into your server's state over time. This project will guide you through installing and configuring Prometheus Node Exporter on a Linux server and monitoring it with Prometheus.

---

## 🎯 Objectives
- Install Prometheus Node Exporter on a Linux server.  
- Configure Node Exporter to run as a systemd service.  
- Integrate Node Exporter with Prometheus for metric scraping.  
- Verify metrics collection and explore key server metrics using PromQL.

---

## 🧩 Prerequisites
- Linux server (Ubuntu 22.04 LTS recommended).  
- Prometheus server installed and running (on the same or a separate machine).  
- SSH access to the Linux server with sudo privileges.  
- Basic knowledge of Linux commands and Prometheus.

---

## 🗂️ Project Tasks Overview
| Task | Description |
|------|--------------|
| **Task 1** | Install Prometheus Node Exporter |
| **Task 2** | Start and Enable Node Exporter as a Service |
| **Task 3** | Configure Prometheus to Scrape Metrics from Node Exporter |
| **Task 4** | Verify and Query Node Exporter Metrics in Prometheus |
| **Task 5** | Explore and Analyze Metrics |

---

## 🧱 Task 1 – Install Prometheus Node Exporter

### Step 1: Download the latest Node Exporter binary
```bash
wget https://github.com/prometheus/node_exporter/releases/download/v1.9.1/node_exporter-1.9.1.linux-amd64.tar.gz
```

![download](img/download.png)

### Step 2: Extract the downloaded tarball
```bash
tar xvfz node_exporter-1.9.1.linux-amd64.tar.gz
cd node_exporter-1.9.1.linux-amd64
```

![extract](img/extract.png)

### Step 3: Move the binary to a directory in your PATH
```bash
sudo cp node_exporter /usr/local/bin/
sudo chown root:root /usr/local/bin/node_exporter
sudo chmod 755 /usr/local/bin/node_exporter
```

![move](img/move.png)

---

## 🧾 Task 2 – Start and Enable Node Exporter as a Service

### Step 1: Create a dedicated user for Node Exporter
```bash
sudo useradd --no-create-home --shell /bin/false node_exporter
```

### Step 2: Create a systemd service file for Node Exporter
```bash
sudo nano /etc/systemd/system/node_exporter.service
```

### Step 3: Add the following content to the file
```ini
[Unit]
Description=Node Exporter
Wants=network-online.target
After=network-online.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=default.target
```

![service](img/service.png)

### Step 4: Reload systemd and start the Node Exporter service
```bash
sudo systemctl daemon-reload
sudo systemctl enable node_exporter
sudo systemctl start node_exporter
```

![start](img/start.png)

### Step 5: Verify that Node Exporter is running
```bash
sudo systemctl status node_exporter
```

![verify-service](img/verify-service.png)

### Step 6: Confirm Node Exporter is accessible
Visit `http://<your-server-ip>:9100/metrics` in a web browser. If running locally, use `http://localhost:9100/metrics`. You should see metrics output starting with `# HELP`.

```bash
curl http://localhost:9100/metrics | grep "node_"
```

![metrics](img/metrics.png)

---

## 📦 Task 3 – Configure Prometheus to Scrape Metrics from Node Exporter

### Step 1: Open the Prometheus configuration file (prometheus.yml)
```bash
sudo nano /etc/prometheus/prometheus.yml
```

### Step 2: Add a new scrape job for Node Exporter
Add the following under `scrape_configs` (adjust the target IP if Prometheus is on a different machine):

```yaml
scrape_configs:
  - job_name: 'node'
    static_configs:
      - targets: ['<node-exporter-ip>:9100']
```

![config](img/config.png)

### Step 3: Save the file and restart Prometheus to apply the changes
```bash
sudo systemctl restart prometheus
```

![restart](img/restart.png)

---

## ♻️ Task 4 – Verify and Query Node Exporter Metrics in Prometheus

### Step 1: Access the Prometheus web interface
Open `http://<prometheus-server-ip>:9090` in your web browser.

![interface](img/interface.png)

### Step 2: Run a test query to verify Node Exporter metrics
In the Prometheus query bar, enter: `up{job="node"}` and execute. It should return a value of 1, indicating the target is up.

![query](img/query.png)

### Step 3: Check the "Targets" page
Navigate to `/targets` in the Prometheus UI to confirm the Node Exporter target is listed and shows "UP."

![targets](img/targets.png)

---

## 🧪 Task 5 – Explore and Analyze Metrics

### Step 1: Query key Node Exporter metrics
Use the Prometheus query interface to run expressions like:
- CPU usage: `100 - (avg by(instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)`
- Memory utilization: `1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)`
- Disk usage: `(1 - (node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"})) * 100`

![explore](img/explore.png)

### Step 2: Create basic time-series graphs using PromQL
In the Graph tab, enter a query like `rate(node_cpu_seconds_total{mode!="idle"}[5m])` to visualize CPU usage over time.

![graph](img/graph.png)

### Step 3: Optionally, set up alert rules
Create an alert rule file (e.g., `/etc/prometheus/rules.yml`) for high CPU:

```yaml
groups:
- name: node_alerts
  rules:
  - alert: HighCPUUsage
    expr: 100 - (avg by(instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100) > 80
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "High CPU usage on {{ $labels.instance }}"
```

Reload Prometheus: `sudo systemctl reload prometheus`

![alerts](img/alerts.png)

---

## ✅ Conclusion

In this project, you installed and configured Prometheus Node Exporter on a Linux server, integrated it with Prometheus, and explored collected metrics. These skills provide a strong foundation for monitoring server health and performance, and you can now extend this setup by adding an advanced visualization tool like Grafana.

---

## 📸 Image Directory

All screenshots used in this documentation are stored in the `img` folder.

```
img/
│── download.png
│── extract.png
│── move.png
│── service.png
│── start.png
│── verify-service.png
│── metrics.png
│── config.png
│── restart.png
│── interface.png
│── query.png
│── targets.png
│── explore.png
│── graph.png
│── alerts.png
```

---

**Author:** Drix  
**Learning Track:** DevOps Hands-on Projects  
**Platform:** AWS Free Tier / Local VM Environment