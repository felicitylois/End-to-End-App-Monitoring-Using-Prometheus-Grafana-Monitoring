# End-to-End-App-Monitoring-Using-Prometheus-Grafana-Monitoring

In this project, I demonstrate how I build a powerful monitoring stack using Prometheus and Grafana for real-time application monitoring.

## **Step 1: Setting Up Prometheus**

Prometheus is an open-source monitoring and alerting toolkit designed for reliability and scalability. It collects metrics from configured targets at given intervals and stores them as time-series data.

### **1. Install Prometheus**

Prometheus can be installed manually or via Docker. To install using Docker:
```
docker run-d \
--name=prometheus \
-p9090:9090 \
  prom/prometheus
```

This command pulls the official Prometheus image and runs it on port **9090**.

### **2. Extract and Move Files (Manual Setup)**

If installing manually:
```
tar xvfz prometheus-*.tar.gz
cd prometheus-*
```

Move the binaries to a standard location:
```
sudomv prometheus /usr/local/bin/
sudomv promtool /usr/local/bin/
```

### **3. Create Configuration File**

Prometheus uses a YAML configuration file (`prometheus.yml`) to define scraping targets.

Example configuration:
```
global:
  scrape_interval: 15s

scrape_configs:
  - job_name:'application'
    static_configs:
      - targets: ['localhost:8080']
```

This tells Prometheus to scrape metrics from your application every 15 seconds.

### **4. Run Prometheus**

Start Prometheus with:
```
prometheus--config.file=prometheus.yml
```

Access the Prometheus UI at:
```
http://localhost:9090
```

You can now query metrics using PromQL (Prometheus Query Language).

<img width="1400" height="670" alt="image" src="https://github.com/user-attachments/assets/ce57a053-5751-4209-b532-9453ff67e19a" />

## **Step 2: Setting Up Grafana**

Grafana is a visualization tool that connects to Prometheus and displays metrics through interactive dashboards.

### **Install Grafana (Docker)**
```
docker run-d \
--name=grafana \
-p3000:3000 \
  grafana/grafana
```

Access Grafana at:
```
http://localhost:3000
```

Default login:

- Username: `admin`
- Password: `admin`

You’ll be prompted to change the password on first login.

<img width="1400" height="665" alt="image" src="https://github.com/user-attachments/assets/0f459586-d421-426f-89b0-a7a97f6106bb" />

Step 3: Connect Prometheus to Grafana

<img width="1400" height="637" alt="image" src="https://github.com/user-attachments/assets/14de7f5e-64a7-4650-a5d6-3f14c1d5456c" />

1. Log into Grafana
2. Navigate to **Settings → Data Sources**
3. Click **Add data source**
4. Select **Prometheus**
5. Enter the URL:

```
http://localhost:9090
```

1. Click **Save & Test**

Once connected, Grafana can now query Prometheus data.

### **Creating Dashboards**

1. Go to **Dashboards → New Dashboard**
2. Add a new panel
3. Use PromQL queries like:

```
rate(http_requests_total[1m])
```

1. Choose visualization (graph, gauge, table, etc.)
2. Save the dashboard

This allows real-time visualization of application metrics such as:

- Request rate
- CPU usage
- Memory consumption
- Error rates

<img width="5464" height="2668" alt="image" src="https://github.com/user-attachments/assets/41260c8d-bc1a-4857-ad65-b0dcb0b24d6b" />


## **Step 4: Setting Up Alerts**

Monitoring is incomplete without alerting. Prometheus provides alert rules, while Grafana can visualize and manage alerts.

### **1. Define Alert Rules in Prometheus**

Update `prometheus.yml`:

```
rule_files:
  -"alert.rules.yml"

```

Create alert.rules.yml:

```
groups:
  - name: example-alert
    rules:
      - alert: HighCPUUsage
        expr: cpu_usage > 80
        for: 1m
        labels:
          severity: warning
        annotations:
          summary:"High CPU usage detected"
```

### **2. Configure Alertmanager**

Prometheus uses Alertmanager to handle alerts.

Run Alertmanager via Docker:
```
docker run-d \
--name=alertmanager \
-p9093:9093 \
  prom/alertmanager
```

  Configure notification channels (email, Slack, etc.) in alertmanager.yml.

  ### **3. Grafana Alerts**

Grafana also supports alerting directly from dashboards:

- Set thresholds on panels
- Configure notification channels
- Trigger alerts based on visualized metrics
