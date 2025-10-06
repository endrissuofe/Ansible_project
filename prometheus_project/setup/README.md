# 🛳️ Setup Prometheus Node Exporter on Kubernetes

## 📘 Introduction
Prometheus is a widely-used monitoring system that collects and processes metrics from various sources. The Node Exporter is a Prometheus exporter that collects hardware and operating system metrics from a system. By deploying Node Exporter on Kubernetes, you can monitor the nodes in your Kubernetes cluster and gain insights into their performance.

---

## 🎯 Objectives
- Understand how Node Exporter collects and exposes system metrics.  
- Deploy Node Exporter as a DaemonSet to run on every cluster node.  
- Configure Prometheus to discover and scrape metrics from Node Exporter pods.  
- Verify metrics collection and query Node Exporter data in Prometheus.  
- Explore key metrics for cluster node health and performance.

---

## 🧩 Prerequisites
- A running Kubernetes cluster (e.g., Minikube, Kind, or a managed service like EKS/GKE/AKS).  
- `kubectl` installed and configured to access the cluster.  
- Prometheus deployed in the cluster (e.g., via Helm or manifests in the `monitoring` namespace).  
- Basic knowledge of Kubernetes resources (DaemonSet, Service) and Prometheus scraping.

---

## ⏱️ Estimated Time
**2–4 hours**

---

## 🗂️ Project Tasks Overview
| Task | Description |
|------|--------------|
| **Task 1** | Understand How Node Exporter Works |
| **Task 2** | Deploy Node Exporter as a DaemonSet |
| **Task 3** | Configure Prometheus to Scrape Metrics from Node Exporter |
| **Task 4** | Verify Metrics in Prometheus |
| **Task 5** | Explore Metrics Provided by Node Exporter |

---

## 🧱 Task 1 – Understand How Node Exporter Works

### Step 1: Overview of Node Exporter
Node Exporter is an official Prometheus exporter that runs on *nix systems and exposes metrics over HTTP on port 9100. It collects data on CPU, memory, disk I/O, network, and filesystem usage from the host OS. In Kubernetes, it's deployed as a DaemonSet to ensure one pod per node, allowing per-node monitoring without kubelet metrics.

Key features:
- Exposes `/metrics` endpoint for Prometheus scraping.
- Supports collectors for various subsystems (e.g., CPU, loadavg, meminfo).
- Configurable via flags to ignore irrelevant metrics (e.g., Docker internals).

![overview](img/overview.png)

### Step 2: Review official documentation
Visit the [Prometheus Node Exporter GitHub](https://github.com/prometheus/node_exporter) for the latest version (v1.9.0 as of February 2025) and collector details.

---

## 🧾 Task 2 – Deploy Node Exporter as a DaemonSet

### Step 1: Create the monitoring namespace (if not exists)
```bash
kubectl create namespace monitoring
```

### Step 2: Create a YAML file for the Node Exporter DaemonSet and Service
```bash
nano node-exporter-ds.yaml
```

### Step 3: Add the following content to the file
```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  labels:
    app.kubernetes.io/component: exporter
    app.kubernetes.io/name: node-exporter
  name: node-exporter
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app.kubernetes.io/component: exporter
      app.kubernetes.io/name: node-exporter
  template:
    metadata:
      labels:
        app.kubernetes.io/component: exporter
        app.kubernetes.io/name: node-exporter
    spec:
      containers:
      - args:
        - --path.sysfs=/host/sys
        - --path.rootfs=/host/root
        - --no-collector.wifi
        - --no-collector.hwmon
        - --collector.filesystem.ignored-mount-points=^/(dev|proc|sys|var/lib/docker/.+|var/lib/kubelet/pods/.+)($|/)
        - --collector.netclass.ignored-devices=^(veth.*)$
        name: node-exporter
        image: prom/node-exporter:v1.9.0
        ports:
          - containerPort: 9100
            protocol: TCP
        resources:
          limits:
            cpu: 250m
            memory: 180Mi
          requests:
            cpu: 102m
            memory: 180Mi
        volumeMounts:
        - mountPath: /host/sys
          mountPropagation: HostToContainer
          name: sys
          readOnly: true
        - mountPath: /host/root
          mountPropagation: HostToContainer
          name: root
          readOnly: true
      volumes:
      - hostPath:
          path: /sys
        name: sys
      - hostPath:
          path: /
        name: root
---
apiVersion: v1
kind: Service
metadata:
  annotations:
    prometheus.io/scrape: 'true'
    prometheus.io/port: '9100'
  labels:
    app.kubernetes.io/component: exporter
    app.kubernetes.io/name: node-exporter
  name: node-exporter
  namespace: monitoring
spec:
  clusterIP: None  # Headless service for direct pod access
  ports:
  - name: node-exporter
    port: 9100
    protocol: TCP
    targetPort: metrics
  selector:
    app.kubernetes.io/component: exporter
    app.kubernetes.io/name: node-exporter
  type: ClusterIP
```

This YAML deploys a DaemonSet using the latest Node Exporter image and a headless Service for endpoint discovery.

![daemonset-yaml](img/daemonset-yaml.png)

### Step 4: Apply the YAML file using kubectl
```bash
kubectl apply -f node-exporter-ds.yaml
```

![apply](img/apply.png)

### Step 5: Verify the deployment
```bash
kubectl get daemonset -n monitoring
kubectl get pods -n monitoring -l app.kubernetes.io/name=node-exporter
```

You should see one pod per node in the `Running` state.

![verify](img/verify.png)

---

## 📦 Task 3 – Configure Prometheus to Scrape Metrics from Node Exporter

### Step 1: Edit the Prometheus configuration to add a scrape job for Node Exporter
Assuming Prometheus is deployed via ConfigMap, edit `prometheus.yml`:

```bash
kubectl edit configmap prometheus-server -n monitoring
```

### Step 2: Add the following scrape config under `scrape_configs`
```yaml
- job_name: 'node-exporter'
  kubernetes_sd_configs:
  - role: endpoints
  relabel_configs:
  - source_labels: [__meta_kubernetes_endpoints_name]
    regex: 'node-exporter'
    action: keep
  - action: labelmap
    regex: __meta_kubernetes_pod_label_(.+)
```

This uses Kubernetes service discovery to target the `node-exporter` endpoints.

![scrape-config](img/scrape-config.png)

### Step 3: Apply the updated Prometheus configuration
If using a ConfigMap, the edit applies immediately. Otherwise, apply the updated ConfigMap:

```bash
kubectl apply -f prometheus-configmap.yaml
```

### Step 4: Restart the Prometheus deployment to load the new configuration
```bash
kubectl rollout restart deployment prometheus-server -n monitoring
```

![restart](img/restart.png)

---

## ♻️ Task 4 – Verify Metrics in Prometheus

### Step 1: Access the Prometheus UI (e.g., by port-forwarding)
```bash
kubectl port-forward -n monitoring deployment/prometheus-server 9090:9090
```

Then open `http://localhost:9090` in your browser.

![ui](img/ui.png)

### Step 2: In the Prometheus UI, run a query to view Node Exporter metrics
Enter `up{job="node-exporter"}` in the query bar. It should return 1 for each Node Exporter instance (one per node).

![query](img/query.png)

### Step 3: Ensure metrics are being collected for all cluster nodes
Check the Targets page (`/targets`) for the `node-exporter` job showing "UP" for each endpoint. Query `node_boot_time_seconds` to confirm per-node data.

![targets](img/targets.png)

---

## 🧪 Task 5 – Explore Metrics Provided by Node Exporter

### Step 1: Query key Node Exporter metrics
In the Prometheus UI, try these PromQL queries:
- Node CPU usage: `100 - (avg by(instance) (irate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)`
- Node memory utilization: `1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)`
- Disk I/O: `rate(node_disk_io_time_seconds_total[5m])`

![explore](img/explore.png)

### Step 2: Visualize metrics
Switch to the Graph tab and query `node_load1` to see load average trends over time.

![graph](img/graph.png)

### Step 3: Set up basic alerts (optional)
Add to Prometheus rules for high load: `node_load1 > 2` for 5m.

---

## ✅ Conclusion
By completing this project, you’ve set up Prometheus Node Exporter on Kubernetes, enabling comprehensive monitoring of node-level metrics. You’ve also integrated Node Exporter with Prometheus, learned to query metrics, and explored the data it provides. This setup can now be extended with dashboards (e.g., Grafana) or alerts for advanced monitoring needs.

---

## 📸 Image Directory

All screenshots used in this documentation are stored in the `img` folder.

```
img/
│── overview.png
│── daemonset-yaml.png
│── apply.png
│── verify.png
│── scrape-config.png
│── restart.png
│── ui.png
│── query.png
│── targets.png
│── explore.png
│── graph.png
```

---

**Author:** Drix  
**Learning Track:** DevOps Hands-on Projects  
**Platform:** AWS Free Tier / Local VM Environment