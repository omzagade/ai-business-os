<p align="center">
  <img src="assets/ai-business-os-banner.png" alt="AI Business OS Banner" width="100%">
</p>
# AI Business OS 🤖

An AI-powered business automation system built using **n8n, Google Gemini, Google Sheets, and Gmail**.

AI Business OS automates customer enquiry processing, lead classification, CRM updates, and personalised sales email generation.

## 🚀 Project Overview

Businesses receive customer enquiries that require manual review, classification, record keeping, and follow-up.

AI Business OS automates this process through an integrated workflow, reducing repetitive tasks and helping businesses respond more efficiently.

## ✨ Key Features

- **Automated Enquiry Capture:** Receives customer enquiries through a webhook.
- **AI-Powered Analysis:** Uses Google Gemini to understand customer requirements.
- **Lead Classification:** Identifies customer intent and assigns priority.
- **CRM Management:** Automatically stores enquiry and customer information in Google Sheets.
- **AI Sales Emails:** Generates personalised sales email drafts for purchase enquiries.
- **Gmail Integration:** Creates email drafts automatically.
- **Error Handling:** Records AI processing failures for tracking.

## ⚙️ Workflow Architecture

```text
Customer Enquiry
       |
       v
     Webhook
       |
       v
  Raw Enquiry Logging
       |
       v
  Google Gemini AI
       |
       v
  Data Extraction
       |
       v
  Lead Classification
       |
       v
  Google Sheets CRM
       |
       v
  Purchase Enquiry?
       |
       +---- Yes ----> AI Sales Email Generator
       |                         |
       |                         v
       |                    Gmail Draft
       |
       +---- No -----> End
       
AI Processing Errors
       |
       v
Error Logging in Google Sheets
```

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Gemini API | AI-powered enquiry analysis and email generation |
| Google Sheets | CRM and enquiry data management |
| Gmail API | Automated email draft creation |
| Webhooks | Customer enquiry reception |

## 📂 Project Structure

```text
ai-business-os/
│
├── workflows/
│   └── ai-business-os-workflow.json
│
├── assets/
├── docs/
├── screenshots/
│
├── README.md
├── LICENSE
├── .gitignore
└── .env.example
```
## 📖 Documentation

- [Setup Guide](docs/SETUP.md) – Installation, configuration, workflow import, and testing instructions.

## 🔐 Security

- API credentials are managed through n8n credentials.
- Sensitive keys and private credentials should never be committed to GitHub.
- Environment files containing actual secrets are excluded from version control.

## 🎯 Project Goals

- Automate repetitive business operations.
- Improve customer enquiry management.
- Demonstrate practical AI integration.
- Build scalable business automation solutions.

## 👨‍💻 Developer

**Om Yogesh Zagade**

AI & Data Science Student | AI Automation Enthusiast

---

⭐ If you find this project interesting, consider giving the repository a star!
## 📸 Project Screenshots

### Complete Workflow
![Workflow Overview](screenshots/workflow-overview.png)

### Successful Execution
![Successful Execution](screenshots/successful-execution.png)

### CRM Dashboard
![CRM Dashboard](screenshots/crm-dashboard.png)