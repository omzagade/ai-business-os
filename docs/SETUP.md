# AI Business OS – Setup Guide

This guide explains how to configure and run the AI Business OS workflow using n8n, Google Gemini, Google Sheets, and Gmail.

## 1. Prerequisites

Before starting, make sure you have:

- Docker Desktop
- n8n
- Google account
- Google Gemini API key
- Google Sheets API access
- Gmail API access
- Hoppscotch for testing webhooks

## 2. Start n8n

If you are using Docker:

1. Open Docker Desktop.
2. Start your n8n container.
3. Open your browser.
4. Visit `http://localhost:5678`.

## 3. Configure Google Gemini

1. Visit Google AI Studio.
2. Generate a Gemini API key.
3. Open n8n Credentials.
4. Create a Header Auth credential.
5. Configure:

| Field | Value |
|---|---|
| Name | x-goog-api-key |
| Value | Your Gemini API key |

6. Save the credential.
7. Connect it to both Gemini HTTP Request nodes.

Never upload your actual API key to GitHub.

## 4. Configure Google Sheets

1. Open Google Cloud Console.
2. Create a Google Cloud project.
3. Enable Google Sheets API and Google Drive API.
4. Create a service account.
5. Generate a JSON key.
6. Configure Google Service Account credentials in n8n.
7. Share your Google Spreadsheet with the service account email.
8. Give it Editor access.

The workflow uses two spreadsheet tabs:

- Raw Enquiries
- AI Business CRM

Make sure the column names match the workflow configuration.

## 5. Configure Gmail

1. Open n8n Credentials.
2. Create or connect a Gmail OAuth2 credential.
3. Complete Google authorization.
4. Select the credential in the Gmail Draft node.

The workflow creates email drafts rather than automatically sending emails.

## 6. Import the Workflow

1. Open n8n.
2. Create a new workflow.
3. Open the workflow menu.
4. Select Import from File.
5. Choose `workflows/ai-business-os-workflow.json`.
6. Reconnect your own credentials to the relevant nodes.
7. Save the workflow.

Imported workflows do not automatically include your private credentials.

## 7. Test the Workflow

Use Hoppscotch to send a POST request to your n8n webhook.

Example JSON body:

```json
{
  "name": "Rahul",
  "email": "rahul@example.com",
  "requirement": "Laptop for programming",
  "budget": 25000
}
```

Expected workflow behaviour:

1. Capture the customer enquiry.
2. Record the raw enquiry in Google Sheets.
3. Analyse the enquiry using Gemini.
4. Classify customer intent and priority.
5. Store processed information in the CRM.
6. Generate a personalised sales email for purchase enquiries.
7. Save the generated email as a Gmail draft.
8. Log AI processing failures when applicable.

## 8. Important Security Notes

- Never upload API keys or service account JSON files.
- Never share private credentials publicly.
- Use your own Google and Gemini credentials.
- Keep sensitive environment files out of version control.
- Review imported workflow nodes before activating them.

## 9. Local Deployment Note

The default configuration runs n8n locally through Docker.

The local webhook is not publicly accessible unless you configure an appropriate hosting or secure tunnelling solution.\

## Public Webhook Access (Cloudflare Quick Tunnel)

AI Business OS can be temporarily accessed through a public HTTPS URL using Cloudflare Quick Tunnel.

### Setup

1. Start Docker Desktop.
2. Ensure the n8n container is running.
3. Open Command Prompt.
4. Run:

   `cloudflared tunnel --url http://localhost:5678`

5. Copy the generated HTTPS URL ending in `.trycloudflare.com`.
6. Use this URL with the production webhook path:

   `/webhook/customer-enquiry`

### Important Notes

- Cloudflare Quick Tunnel provides temporary public access.
- The computer and n8n container must remain running.
- The tunnel URL may change when restarted.
- The webhook is protected using Header Authentication.
- This setup is intended for testing and demonstration, not permanent production hosting.
