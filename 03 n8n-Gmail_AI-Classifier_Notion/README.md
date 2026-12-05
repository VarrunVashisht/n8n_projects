# 🤖 AI Email Classifier to Notion (`n8n` + Gemini + Notion)

An automated email intelligence pipeline built with **n8n**, **Google Gemini**, and **Notion**. It monitors incoming Gmail messages, uses AI to classify priority and category, summarizes email content, extracts action items and meeting dates, and logs structured records directly into a Notion database.

---

## 📸 Project Overview

### n8n Workflow Architecture
The workflow (`Gmail_AI_Notion.json`) polls Gmail every minute, sends email snippets to Google Gemini for structured JSON analysis, parses the response, and creates a new database page in Notion.

![Workflow Architecture](Screenshot-n8n-workflow.png)

### AI Prompt & Classification Rules
The **Email Classifier -> Summarizer** node uses `models/gemini-3.5-flash-lite` (temperature `0.2`) to evaluate incoming email snippets and enforce a strict JSON output schema.

![AI Prompt Configuration](Screenshot-n8n-AI_UserRole_Prompt.png)

### JSON Parsing & Data Extraction
The **Parse Data** node strips any Markdown code fences (` ```json `) from the Gemini response and converts the raw text into a clean JSON object for downstream mapping.

![JSON Parsing Step](Screenshot-n8n-Parsing_Data.png)

### Notion Intelligence Database
Processed emails are automatically saved to the **n8n-Gmail_AI-Classifier_Notion** database with mapped properties for Title, Priority, Category, Summary, Action Items, Meeting Date, and Sender Email.

![Notion Database Output](Screenshot-Notion-Database.png)

---

## ⚙️ How the Workflow Works

1. **Gmail Trigger (`Gmail Trigger`)**
   * Polls the connected Gmail inbox **every minute** for new incoming messages.
2. **AI Classification & Summarization (`Email Classifier -> Summarizer`)**
   * Sends the email snippet (`$json.snippet`) to **Google Gemini (`gemini-3.5-flash-lite`)** with instructions to return valid JSON containing:
     * `important`: Boolean (`true` / `false`) indicating whether action or a response is required
     * `priority`: `"high"`, `"medium"`, or `"low"`
     * `category`: `"meeting"`, `"support"`, `"invoice"`, or `"other"`
     * `summary`: Concise summary of the email
     * `action items`: Array of extracted tasks (or `[]` if none)
     * `meeting_date`: Extracted date in `YYYY-MM-DD` format (or `null`)
3. **Response Cleanup (`Parse Data`)**
   * Extracts the generated text from `candidates[0].content.parts`, removes any Markdown formatting (` ```json `), and parses it into a structured `parsed` object.
4. **Notion Logging (`Create a database page`)**
   * Creates a new page in the target Notion database (`n8n-AI_Email_Intelligence_System`) and maps the parsed fields to the corresponding Notion columns (`Title`, `Priority`, `Category`, `Summary`, `Action Items`, `Meeting Date`, and `Email`).

---

## 🗄️ Notion Database Schema

Ensure your target Notion database contains the following properties before running the workflow:

| Property Name | Notion Property Type | Mapped Value |
| :--- | :--- | :--- |
| **Title** | Title | `parsed.summary` |
| **Priority** | Select (`high`, `medium`, `low`) | `parsed.priority` |
| **Category** | Select (`meeting`, `support`, `invoice`, `other`) | `parsed.category` |
| **Summary** | Text (`rich_text`) | `parsed.summary` |
| **Action Items** | Text (`rich_text`) | `parsed['action items']` (comma-separated) |
| **Meeting Date** | Date | `parsed.meeting_date` |
| **Email** | Text (`rich_text`) | Sender (`From` header from Gmail Trigger) |

---

## 🚀 Setup & Configuration

1. **Import the Workflow**
   * Open your n8n instance and import `Gmail_AI_Notion.json`.
2. **Connect Credentials**
   * **Gmail**: Attach your Gmail OAuth2 credentials to the **Gmail Trigger** node.
   * **Google Gemini**: Attach your Google Gemini (PaLM) API credentials to the **Email Classifier -> Summarizer** node.
   * **Notion**: Attach your Notion API integration credentials to the **Create a database page** node and select your target database.
3. **Note on Null Meeting Dates**
   * If `meeting_date` is `null`, Notion's date parser may default to `January 1, 1970` unless handled conditionally or left blank. To prevent epoch timestamps on non-meeting emails, update the **Meeting Date** expression in the Notion node to: `{{ $json.parsed.meeting_date || '' }}`.
4. **Activate**
   * Publish/activate the workflow to begin automatically triaging incoming emails into Notion.