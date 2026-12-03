# 📬 Smart Email Router (n8n Automation)

An automated email triage and logging pipeline built with **n8n**. It monitors an inbox for unread emails, categorizes incoming messages based on subject-line keywords, automatically applies Gmail labels or sends real-time Slack alerts, and logs every processed email into a central **Google Sheets** database.

---

## 📸 Project Overview

### n8n Workflow Architecture
The workflow (`Smart Email Router.json`) polls Gmail every minute for unread messages, evaluates rules in a Switch node, executes category-specific actions, merges the data streams, and appends a structured record to Google Sheets.

![Workflow Architecture](Screenshot-workflow.png)

### Real-Time Slack Lead Alerts
When an incoming email subject contains `"lead"`, the workflow immediately notifies the designated user in Slack via the **n8n-Smart-Messanger-Bot** with the sender, subject, and timestamp.

![Slack Notification](Screenshot-Slack-Notification.jpg)

### Google Sheets Audit Log
All categorized emails (`Lead`, `Invoice`, and `Other`) are merged and logged into the `n8n_Smart_Email_Router` tab inside the `n8n-projects` spreadsheet.

![Google Sheets Log](Screenshot-GSheet-Database_2.png)

---

## ⚙️ How the Workflow Works

1. **Gmail Trigger (`Gmail Trigger`)**
   * Polls the connected Gmail account **every minute** filtering exclusively for `unread` emails.
2. **Keyword Classification (`Switch`)**
   * Evaluates the email's `Subject` line (case-insensitive) and routes it into one of four outputs:
     * **Invoice (`contains "invoice"`)**: Applies a specific Gmail label (`Label_2995658320206079923`) and tags the record with `Category: Invoice`.
     * **Lead (`contains "lead"`)**: Sends a direct Slack alert to user `varunavashisht` (`U0CLNC8J205`) and tags the record with `Category: Lead`.
     * **Urgent (`contains "urgent"`)**: Configured rule output ready for custom escalation nodes.
     * **Fallback (Default)**: Applies a general Gmail label (`Label_8507290144586509112`) and tags the record with `Category: Other`.
3. **Standardization & Merge (`Invoice Branch`, `Lead Branch`, `Fallback Branch`, `Merge`)**
   * Each active branch formats the payload into four standardized fields (`From`, `Subject`, `Received_Time`, and `Category`) before combining all streams through a 3-input **Merge** node.
4. **Database Logging (`Append row in sheet`)**
   * Appends a new row to Google Sheets (`n8n_Smart_Email_Router`) containing `Sender`, `Subject`, `Received Time`, and `Category`.

---

## 🚀 Setup & Configuration

1. **Import the Workflow**
   * Open n8n and import `Smart Email Router.json`.
2. **Connect Credentials**
   * **Gmail**: Attach your Gmail OAuth2 credentials to `Gmail Trigger`, `Send Email To Label Folder`, and `Send Email To Label Folder2`. Update the `labelIds` to match your own Gmail labels.
   * **Slack**: Attach your Slack API credentials to `Send a message` and select your target user or channel.
   * **Google Sheets**: Attach your Google Sheets OAuth2 credentials to `Append row in sheet` and select your target spreadsheet and worksheet.
3. **Activate**
   * Toggle the workflow to **Active** so it continuously polls for new unread messages.