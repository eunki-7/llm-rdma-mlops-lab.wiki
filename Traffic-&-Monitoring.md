# Traffic & Monitoring

We use **HAProxy + Prometheus + Grafana + DCGM** to monitor system and model health.

---

## ▶️ Start Monitoring Stack

```bash
cd 60-traffic-monitoring
docker compose up -d
```

---

## 🌐 Access

* Grafana: `http://<router>:3000` (default: admin/admin)
* Prometheus: `http://<router>:9090`
* Alertmanager: `http://<router>:9093`

---

## 📊 Metrics

* **GPU**: DCGM exporter (utilization, memory, power)
* **CPU/Memory**: node\_exporter
* **Containers**: cAdvisor
* **Traffic**: HAProxy exporter
* **Model**: vLLM `/metrics`

---

## 🚨 Alerts

* GPU utilization > 95% for 3 minutes
* vLLM latency p95 > 1.5s
* Disk usage < 10% available

---

## 🖼️ Monitoring Diagram
<img width="1024" height="1024" alt="5" src="https://github.com/user-attachments/assets/59921f81-1a6c-4ab0-a45e-69e610c2a681" />
