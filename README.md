# 🚀 Leadflow-AI (End-to-End Lead Processor)

An intelligent lead processing and prioritization system built using **n8n**, designed to automatically ingest, score, enrich, and route leads with minimal manual intervention.

> 💡 Built to help sales teams focus on high-value opportunities by automating lead triaging and prioritization.

## 📌 Overview

This system automates the complete lifecycle of lead handling:

- Captures leads from Google Forms
- Scores them using rule-based logic
- Enriches them using an LLM
- Categorizes them into priority buckets
- Routes high-priority leads instantly to Slack
- Logs all leads into Google Sheets for tracking

## 💡 Why This Project?

Sales teams often spend significant time manually filtering and prioritizing leads.

This system:

* ⚡ Reduces response time for high-value leads
* 🤖 Automates repetitive triaging tasks
* 📈 Improves conversion rates through prioritization
* 🧩 Provides a scalable and extensible workflow


## 📸 Workflow Diagram

![Workflow](assets/workflow.png)

## 🎥 Demo

[![Workflow Demo](assets/workflow.gif)]()


## ✨ Features

- 🔄 **Automated Lead Ingestion** from Google Forms (via Google Sheets)
- 🧠 **Custom Lead Scoring Engine** using Python
- 🤖 **LLM-Powered Summarization** using Groq
- 🚦 **Smart Categorization**: HOT / WARM / COLD
- 📩 **Real-Time Slack Alerts** for high-priority leads
- 📊 **Centralized Tracking** in Google Sheets
- ⚡ **Low-Code Orchestration** using n8n


## 🏗 Architecture

### 🔁 Workflow Pipeline

```
Google Forms
⬇
Google Sheets
⬇
n8n Workflow
⬇
Code Node (Python)
⬇
LLM Enrichment (Groq)
⬇
Priority Decision
├── 🔥 HOT → Slack Notification
└── 📊 ALL → Google Sheets Log  
```

### 🧩 Key Design Decisions

* **n8n**: Enables rapid development and orchestration of automation workflows
* **Python Node**: Provides flexibility for implementing custom scoring logic
* **Groq LLM**: Fast and efficient summarization of lead data
* **Slack Integration**: Ensures immediate visibility for high-priority leads
* **Google Sheets**: Acts as both ingestion source and persistent datastore

## 📌 Example Output

### 🔥 Slack Notification (HOT Lead)

```text
🔥 HOT LEAD ALERT

Name: John Doe  
Company: Acme Corp  
Role: Director  
Estimated Volume: 12,000 orders/month  

Summary:
"High-volume enterprise lead seeking logistics optimization with multiple service requirements..."
```
<p align="center">
  <img src="assets/slack_notification.gif" alt="Slack Notification" width="300">
</p>

### 📊 Google Sheets Entry

| Priority | Name     | Company | Score | Summary |
| -------- | -------- | ------- | ----- | ------- |
| HOT      | John Doe | Acme    | 7     | ...     |


## 🧠 Lead Scoring Logic

The scoring system evaluates leads across three dimensions:

### 1. 📦 Volume Score

* `> 10,000` orders → 4 points
* `1,000 – 10,000` → 2 points
* `< 1,000` → 1 point

### 2. 🧑‍💼 Authority Score

* Executives (Owner, VP, Director) → 2 points

### 3. 🧩 Needs Score

* 3+ needs → 2 points
* 2 needs → 1 point

### 🚦 Priority Thresholds

* 🔥 **HOT**: Score ≥ 6
* 🟡 **WARM**: Score ≥ 4
* ❄️ **COLD**: Score < 4

## 🛠 Tech Stack

* **Automation**: n8n
* **Scripting**: Python (n8n Code Node)
* **LLM**: Groq API
* **Data Storage**: Google Sheets
* **Notifications**: Slack

## 🚀 Getting Started

### ✅ Prerequisites

* n8n instance (cloud or self-hosted)
* Groq API Key
* Google Cloud credentials (Sheets access)
* Slack App (webhook or bot token)

### ⚙️ Installation

```bash
git clone https://github.com/shre-yes/Leadflow-AI.git
cd Leadflow-AI
```

### 🔌 Setup Steps

1. **Import Workflow**

   * Upload `lead_processing_system.json` into your n8n instance

2. **Configure Credentials**

   * Google Sheets OAuth2
   * Groq API Key (in Basic LLM node)
   * Slack credentials (channel: `hot_leads`)

3. **Prepare Google Sheet**

   Ensure the following columns exist:

   * Date
   * Priority
   * Priority Score
   * Full Name
   * Company
   * Email
   * Phone Number
   * Designation
   * Estimated Monthly Order Volume
   * Requested Services
   * Summary

4. **Activate Workflow**

   * Publish/Execute the workflow in n8n

## 📁 Project Structure

```plaintext
leadflow_ai/
├── .gitignore
├── README.md
├── assets/
│   ├── slack_notification.gif
│   ├── workslow.gif
│   └── workflow.png
└── lead_processing_system.json
```

## 🗺 Future Scope
* [ ] CRM integration (HubSpot / Salesforce)
* [ ] Automated email follow-ups
* [ ] Lead deduplication
* [ ] ML-based predictive scoring
* [ ] Analytics dashboard

## 📄 License

This project is licensed under the MIT License.
