# ForenWAF Monitor

**ForenWAF Monitor** is an automated forensic monitoring tool for Web Application Firewalls (WAF).  
It collects and classifies web attacks from ModSecurity JSON logs, stores the data in InfluxDB, and provides real-time visualization through Grafana, with AI-based analysis via Gemini.

---

## 🚀 Key Features

- Automated installation on Debian/Ubuntu via `install.sh`
- Real-time parsing of ModSecurity logs
- InfluxDB integration for structured attack storage
- Grafana dashboard for live data visualization
- Gemini AI reports for intelligent attack summaries
- Runs as a systemd service

---

## 📊 Sample Grafana Dashboard

![Grafana Dashboard](grafana/grafana_dashboard.png)




## ⚙️ Quick Setup

```bash
chmod +x install.sh
sudo ./install.sh
```

The script will prompt for:
- InfluxDB URL & Token
- Gemini API Key
- ModSecurity JSON log path
- Bucket names and polling interval

> After installation, the service runs automatically and logs activity to `/opt/forenwaf_monitor/Forenwaf_monitor.log`.

---

## 📊 Grafana Dashboard (Optional)

- Import `grafana/forenwaf_dashboard.json` in Grafana
- Choose your InfluxDB source
- View real-time attack types, summaries, and AI analysis

---

## 🧠 Manual AI Trigger


To manually run a Gemini AI report:

```bash
sudo run_ai_report.sh
```

---

## 📂 Project Structure

```
install.sh              → Automated setup script  
main.py                 → Core monitoring logic  
run_ai_report.sh        → AI report generator  
.env                    → Configuration (auto-created)  
grafana/forenwaf_dashboard.json → Optional dashboard
```

---

## 📄 License

MIT

---

## 🙌 Contributions

Feel free to fork and improve.
