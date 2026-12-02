# 📬 Automated Contact Us Form (n8n + Google Sheets + Gmail)

An automated lead-capture and acknowledgment workflow built with **n8n**. It uses n8n's native Form Trigger to collect user inquiries, automatically logs or updates records in a **Google Sheets** database, and sends an instant confirmation email via **Gmail**.

---

## 📸 Project Overview

### 1. n8n Automation Workflow
The workflow (`contactus_workflow.json`) connects three core nodes in a clean, linear pipeline: **Contact Us Form** $\rightarrow$ **Update GSheet Database** $\rightarrow$ **Send a message**.

![n8n Workflow](Screenshot-ContactUs-n8n-Workflow.png)

### 2. Hosted Contact Us Form
An n8n-hosted web form that collects `First Name`, `Last Name`, `Email`, `City` (defaulting to `Melbourne`), and a custom `Message`.

![Contact Us Form](Screenshot-ContactUs-Form-Submission.png)

### 3. Google Sheets Database (`User_Database`)
Form submissions are automatically synced to a Google Sheet, matching on the `Email` column so repeat submissions update existing rows rather than creating duplicates.

![Google Sheets Database](Screenshot-GSheet-Database.png)

### 4. Automated Confirmation Email
Once saved to the database, the user immediately receives a personalized confirmation email via Gmail.

![Confirmation Email](Screenshot-EmailReceived.jpg)

---

## ⚙️ How It Works

| Step | Node Name | Node Type | Description |
| :--- | :--- | :--- | :--- |
| **1** | **Contact Us Form** | `Form Trigger` | Generates a public/test web form with required fields (`First Name`, `Last Name`, `Email`) and optional fields (`City`, `Message`). |
| **2** | **Update GSheet Database** | `Google Sheets` | Uses the `appendOrUpdate` operation on the `User_Database` tab. Matches records using `Email` and logs `First Name`, `Last Name`, `City`, `Message`, and `Submit at` (`submittedAt`). |
| **3** | **Send a message** | `Gmail` | Sends a personalized acknowledgment email greeting the user by their `First Name`. |

---

## 🚀 Setup & Configuration

1. **Import the Workflow**
   * Open your n8n dashboard and create a new workflow.
   * Click **Menu (`...`)** $\rightarrow$ **Import from File** and select `contactus_workflow.json`.

2. **Connect Google Sheets**
   * Create a Google Sheet with a tab named `User_Database` and the following header columns in Row 1:
     `First Name` | `Last Name` | `Email` | `City` | `Message` | `Submit at`
   * Open the **Update GSheet Database** node, select your **Google Sheets OAuth2** credential, and choose your spreadsheet (`YOUR_GOOGLE_SHEET_ID`).

3. **Connect Gmail**
   * Open the **Send a message** node and connect your **Gmail OAuth2** credential.
   * *(Tip)* Update the **To** (`sendTo`) field to `={{ $('Contact Us Form').item.json.Email }}` so confirmation emails are dynamically routed to each person who submits the form.

4. **Test & Activate**
   * Click **Test workflow** in n8n to open the test form URL, submit a sample entry, and verify the new row in Google Sheets and the confirmation email in your inbox.
   * Toggle the workflow to **Active** to start accepting live submissions.