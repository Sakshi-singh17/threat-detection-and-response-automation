# 🚨 Threat Detection & Automated Response System (Mini SOAR using Wazuh + n8n)

![Status](https://img.shields.io/badge/status-in%20progress-yellow)

## 🚧 Project Status: Work in Progress

This project is actively being developed. New features, improvements, and integrations are being added continuously.

✔️ Current Focus:
- Building automated response workflows
- Improving decision logic
- Adding more integrations
  
## 📌 Overview
This project demonstrates a **Security Automation and Response workflow** built using Wazuh, VirusTotal, and n8n.

Instead of stopping at alert enrichment, this system **automatically analyzes, decides, and responds to threats** — similar to enterprise SOAR platforms.

> 💡 *Goal:* Reduce manual SOC effort by automating alert triage and response.

---

## ⚙️ Architecture


Wazuh → n8n (Webhook) → VirusTotal → Decision Engine → Actions


### 🔄 Flow:
1. Wazuh detects a security alert  
2. Alert is sent to n8n via webhook  
3. n8n extracts indicators (hash/IP)  
4. VirusTotal API is queried  
5. Based on results, automated actions are triggered  

---

## 🚀 Key Features

### 🔍 1. Intelligent Alert Processing
- Parses Wazuh alerts dynamically
- Extracts hashes, IPs, and severity levels

### 🧠 2. Decision-Based Automation (Core Highlight)
- If **malicious** → trigger response
- If **clean** → auto-close/log
- If **critical severity** → escalate immediately

### 🔗 3. Multi-Tool Orchestration
- VirusTotal → Threat Intelligence
- Slack/Email → Notification
- Ticketing system → Incident tracking

### ⚡ 4. Fully Automated Response
- No human intervention required
- Real-time alert handling

### 🔁 5. Error Handling & Reliability
- Retry logic for failed API calls
- Workflow stability using n8n

---

## 🆚 Traditional vs This Project

| Feature | Wazuh + VirusTotal (Default) | This Project |
|--------|-----------------------------|-------------|
| Enrichment | ✅ Yes | ✅ Yes |
| Decision Making | ❌ No | ✅ Yes |
| Automated Response | ❌ No | ✅ Yes |
| Multi-Tool Integration | ❌ Limited | ✅ Extensive |
| Alert Triage | ❌ Manual | ✅ Automated |

---

## 🧰 Tech Stack

- **SIEM**: Wazuh  
- **Automation Engine**: n8n  
- **Threat Intelligence**: VirusTotal API  
- **Notification**: Slack / Email  
- **Optional**: Ticketing system (Jira / ServiceNow)

---

## 🔄 Workflow Logic

### 📥 Step 1: Alert Ingestion
- Wazuh sends alert → n8n webhook

### 🔍 Step 2: Indicator Extraction
- Parse alert JSON
- Extract:
  - File hash
  - IP address
  - Severity level

### 🌐 Step 3: Threat Intelligence Check
- Query VirusTotal API

### 🧠 Step 4: Decision Engine

- 🔴 If malicious:
  - Send Slack alert
  - Create incident ticket
  - (Optional) Block IP

- 🟢 If clean:
  - Log and close alert silently

- ⚠️ If critical severity:
  - Immediate escalation (email/page)

### 📤 Step 5: Response Actions
- Notifications
- Ticket creation
- Logging

---

## 🎯 Use Cases

- SOC Level 1 alert triage automation  
- Malware hash verification  
- Suspicious IP analysis  
- Reducing alert fatigue  
- Faster incident response  

---

## 💡 Why This Project Matters

- Demonstrates **real-world SOC workflow understanding**
- Shows **automation mindset**, not just tool usage
- Mimics **enterprise SOAR platforms** like:
  - Splunk SOAR  
  - Palo Alto Cortex XSOAR  

> 🧠 Built a cost-effective SOAR-like system using open-source tools

---

## 🧪 Future Enhancements

- Add automated IP blocking via firewall  
- Integrate more threat intel sources  
- Dashboard for monitoring workflows  
- Machine learning-based alert prioritization  

---

## 📸 Screenshots (Optional)
_Add screenshots of:_
- n8n workflow  
- Wazuh alert sample  
- Slack notification  

---

## 🏁 Conclusion

This project goes beyond basic SIEM usage by implementing **end-to-end automated threat detection and response**.

> ✅ Detect → Enrich → Decide → Act → Notify  
> Instead of just: Detect → Enrich  
