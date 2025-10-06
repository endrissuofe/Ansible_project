# 🔔 Configuring Uptime Monitoring using Gatus

## 📘 Introduction
Ensuring that your services and websites are available and performing as expected is crucial for maintaining user satisfaction and trust. Gatus is a simple yet powerful tool for monitoring the uptime of services and websites. This project will guide you through setting up Gatus to monitor the availability of a website or API endpoint and receive alerts when it becomes unavailable.

---

## 🎯 Objectives
- Install and run Gatus using Docker on a local machine.  
- Configure Gatus with a YAML file to monitor HTTP endpoints.  
- Test monitoring with live and simulated endpoints.  
- Set up alerting for downtime notifications (e.g., via Slack).  
- Explore the Gatus dashboard for visualization and customization.

---

## 🧩 Prerequisites
- Docker installed on your machine (Linux, macOS, or Windows with WSL).  
- Basic knowledge of YAML and command-line operations.  
- A Slack workspace for testing alerts (optional, but recommended).  

---

## ⏱️ Estimated Time
**1–2 hours**

---

## 🗂️ Project Tasks Overview
| Task | Description |
|------|--------------|
| **Task 1** | Install and Set Up Gatus Locally |
| **Task 2** | Create a Basic Configuration File |
| **Task 3** | Test the Setup with Live Endpoints |
| **Task 4** | Configure Alerts for Downtime |
| **Task 5** | Explore and Customize the Gatus Dashboard |

---

## 🧱 Task 1 – Install and Set Up Gatus Locally

### Step 1: Install Docker if it’s not already installed
Follow the official Docker installation guide for your OS:  
- Ubuntu: `sudo apt update && sudo apt install docker.io -y`  
- macOS: Download from [docker.com](https://www.docker.com/products/docker-desktop/)  
- Windows: Use Docker Desktop.

Verify: `docker --version`

![docker-install](img/docker-install.png)

### Step 2: Pull the Gatus Docker image
```bash
docker pull twinproduction/gatus:latest
```

![pull](img/pull.png)

### Step 3: Create a directory for Gatus configuration
```bash
mkdir -p ~/gatus/config
cd ~/gatus
```

### Step 4: Start Gatus using Docker with a basic setup
```bash
docker run -d \
  --name gatus \
  -p 8080:8080 \
  -v $(pwd)/config:/config \
  twinproduction/gatus:latest
```

This mounts the local `config` directory to `/config` in the container for persistent configuration.

![start](img/start.png)

### Step 5: Access the Gatus dashboard
Open `http://localhost:8080` in your browser. You should see the Gatus dashboard (initially with no endpoints).

![dashboard](img/dashboard.png)

---

## 🧾 Task 2 – Create a Basic Configuration File

### Step 1: Create a config.yaml file
```bash
nano config/config.yaml
```

### Step 2: Add a simple configuration to monitor a website
```yaml
endpoints:
  - name: httpbin
    url: http://httpbin.org/status/200
    interval: 30s
    conditions:
      - "[STATUS] == 200"
```

This monitors the HTTP endpoint and checks if the status code is 200.

![basic-config](img/basic-config.png)

### Step 3: Restart the Gatus container to apply the configuration
```bash
docker restart gatus
```

Refresh the dashboard; the "httpbin" endpoint should appear and show as healthy.

![restart](img/restart.png)

---

## 📦 Task 3 – Test the Setup with Live Endpoints

### Step 1: Add another endpoint to the config.yaml file
Edit `config/config.yaml` to add:
```yaml
endpoints:
  - name: httpbin
    url: http://httpbin.org/status/200
    interval: 30s
    conditions:
      - "[STATUS] == 200"
  - name: google
    url: https://www.google.com
    interval: 30s
    conditions:
      - "[STATUS] == 200"
      - "[RESPONSE_TIME] < 1000"
```

This adds monitoring for Google with a response time condition under 1 second.

![add-endpoint](img/add-endpoint.png)

### Step 2: Restart Gatus and verify the new endpoint
```bash
docker restart gatus
```

Check the dashboard; both endpoints should be healthy.

![verify](img/verify.png)

### Step 3: Simulate a failure by adding a non-existent endpoint
Add to `config.yaml`:
```yaml
  - name: nonexistent
    url: http://nonexistent.example.com
    interval: 30s
    conditions:
      - "[STATUS] == 200"
```

Restart Gatus and observe the endpoint turn unhealthy after a few checks.

![simulate-failure](img/simulate-failure.png)

---

## ♻️ Task 4 – Configure Alerts for Downtime

### Step 1: Choose an alerting method, such as Slack
Create a Slack app and get a webhook URL from [api.slack.com/apps](https://api.slack.com/apps) (Incoming Webhooks).

### Step 2: Add an alert configuration to config.yaml
Update the "httpbin" endpoint in `config.yaml`:
```yaml
  - name: httpbin
    url: http://httpbin.org/status/200
    interval: 30s
    conditions:
      - "[STATUS] == 200"
    alerts:
      - type: slack
        enabled: true
        channel: "#alerts"  # Your Slack channel
        webhook: "https://hooks.slack.com/services/YOUR/SERVICE/HOOK"  # Replace with your webhook
        failure-threshold: 2  # Alert after 2 failures
        success-threshold: 3  # Resolve after 3 successes
        description: "httpbin is down!"
```

Remove or comment out the "nonexistent" endpoint to avoid constant alerts.

![alert-config](img/alert-config.png)

### Step 3: Restart Gatus to apply changes
```bash
docker restart gatus
```

### Step 4: Test the alerting by simulating downtime
Temporarily change the "httpbin" URL to a failing one (e.g., `http://httpbin.org/status/500`), restart, and wait for alerts in Slack. Revert to test resolution.

![test-alert](img/test-alert.png)

---

## 🧪 Task 5 – Explore and Customize the Gatus Dashboard

### Step 1: View endpoint details
On the dashboard, click on an endpoint to see uptime history, response times, and charts.

### Step 2: Group endpoints
Add `group: external` to endpoints in `config.yaml` for organization, then restart Gatus.

### Step 3: Customize display
In `config.yaml`, add `display-slack-username: gatus` under alerts for branded notifications. Explore themes or metrics export in the UI.

![explore](img/explore.png)

---

## ✅ Conclusion
In this project, you learned how to set up and configure Gatus for monitoring uptime and performance of services and websites. You explored essential features like endpoint monitoring, alerting, and dashboard visualization. With this knowledge, you can expand your configuration to monitor multiple services, integrate with advanced alerting tools, and deploy Gatus in production environments.

---

## 📸 Image Directory

All screenshots used in this documentation are stored in the `img` folder.

```
img/
│── docker-install.png
│── pull.png
│── start.png
│── dashboard.png
│── basic-config.png
│── restart.png
│── add-endpoint.png
│── verify.png
│── simulate-failure.png
│── alert-config.png
│── test-alert.png
│── explore.png
```

---

**Author:** Drix  
**Learning Track:** DevOps Hands-on Projects  
**Platform:** AWS Free Tier / Local VM Environment