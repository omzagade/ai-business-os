<p align="center">
  <img src="assets/ai-business-os-banner.png" alt="AI Business OS Banner" width="100%">
</p>
# AI Business OS 🤖

An AI-powered business automation system built using **n8n, Google Gemini, Google Sheets, and Gmail**.

AI Business OS automates customer enquiry processing, lead classification, CRM updates, and personalised sales email generation.

## 🚀 Project Overview
## 🏗️ System Architecture

![AI Business OS Architecture](assets/ai-business-os-architecture.png)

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

## 🚀 Demo

AI Business OS automates the customer enquiry process from start to finish.
### ▶️ Watch the Project Demo

[![AI Business OS Demo](screenshots/workflow-overview.png)](https://youtu.be/7SeWwM4NHuc)

[Watch the full AI Business OS demonstration on YouTube](https://youtu.be/7SeWwM4NHuc)
### How It Works

1. A customer submits an enquiry through a webhook.
2. The enquiry is automatically stored in Google Sheets.
3. Google Gemini analyses the customer's requirement and identifies their intent and priority.
4. The processed information is added to the CRM.
5. For purchase enquiries, Gemini generates a personalised sales email.
6. The email is saved as a Gmail draft for review.
7. If AI processing fails, the system records the failure.

### Demo Screenshots

Explore the screenshots below to see the workflow, successful execution, and CRM dashboard.

## 🛠️ Technical Highlights

- **Workflow Automation:** Designed multi-step automation workflows using n8n.
- **AI Integration:** Integrated Google Gemini API for customer enquiry analysis and personalised email generation.
- **API Integration:** Connected external services using HTTP Request nodes and REST APIs.
- **Data Processing:** Used JavaScript and JSON parsing to structure and process AI-generated responses.
- **CRM Automation:** Automated customer data storage and management using Google Sheets.
- **Email Automation:** Generated personalised sales emails and saved them as Gmail drafts.
- **Error Handling:** Implemented an error-handling branch to record failed AI processing attempts.
- **Webhook Integration:** Built a POST webhook to receive customer enquiries automatically.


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

## 🔮 Future Improvements

- **Cloud Deployment:** Deploy n8n to a cloud server for continuous availability.
- **Customer Dashboard:** Build a web-based dashboard to monitor enquiries and leads.
- **Automated Follow-ups:** Schedule personalised follow-up emails for customers.
- **Advanced Lead Scoring:** Improve lead prioritisation using customer behaviour and enquiry data.
- **Business Analytics:** Generate automated reports with customer trends and sales insights.

## 🧪 Testing & Validation

AI Business OS has been tested with multiple customer enquiry scenarios.

| Test Scenario | Expected Result | Status |
|---|---|---|
| Purchase enquiry | AI analysis and sales email generation | ✅ Passed |
| General enquiry | Routed to False branch | ✅ Passed |
| CRM integration | Customer data saved in Google Sheets | ✅ Passed |
| Gemini integration | Enquiry analysed successfully | ✅ Passed |
| Gmail integration | Sales email draft created | ✅ Passed |
| Webhook authentication | Unauthorized requests restricted | ✅ Passed |

Both purchase and general enquiry workflows have been successfully tested.
