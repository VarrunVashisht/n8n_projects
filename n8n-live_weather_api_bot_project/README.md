Here is a complete, easy-to-understand **README.md** for your project based on the HTML web trigger form and the n8n automation workflow.

---

# 🌦️ Secure Weather Alert Webhook System

An end-to-end event-driven automation system that securely triggers real-time weather alerts via a web frontend and an **n8n** automation workflow, featuring **HMAC-SHA256 signature verification**, timestamp anti-replay checks, rate limiting, and real-time severity parsing.

---

## 📸 System Overview & Workflow

### Architectural Flow

The client signs the weather alert payload using a shared secret and sends it via an HTTP POST request. n8n validates the authenticity, prevents replay attacks and abuse, fetches data from WeatherAPI, and returns a formatted alert.

### n8n Automation Pipeline

The complete n8n workflow implementing cryptographic verification, validation, API integration, and formatting:

### Frontend Web Form

A sleek, responsive dark-mode UI allowing users to input a city and test-user ID to send signed JSON payloads:

---

## 🚀 Key Features

* **🔐 Cryptographic Signing (HMAC-SHA256):** The frontend computes a secure HMAC hash of the JSON payload on submission using a shared secret key, verifying client authenticity.
* **⏱️ Anti-Replay Timestamp Protection:** Requests expire after 5 minutes (`300` seconds) to prevent intercepted payload replays.
* **🛡️ User Rate Limiting:** Limits users to 5 requests per minute using in-workflow state tracking to prevent spamming.
* **🌍 Live Weather API Integration:** Integrates with WeatherAPI to fetch live temperatures, humidity, wind, and conditions.
* **⚠️ Severity Classification:** Automatically detects extreme weather conditions (`Hot >= 35°C`, `Cold <= 10°C`, or `Stormy`) versus `Normal` conditions.

---

## 🛠️ Tech Stack

* **Frontend:** HTML5, CSS3 (Modern dark-mode UI), JavaScript (Web Crypto API for SubtleCrypto HMAC)
* **Backend Automation:** n8n (Workflow Automation Platform)
* **Data Source:** WeatherAPI.com (Current weather conditions)
* **Security:** HMAC-SHA256, HTTP custom headers (`x-signature`, `x-timestamp`), sliding-window rate limiter

---

## 📦 Project Structure

```text
n8n-projects/
├── index.html            # Frontend trigger form with SubtleCrypto signature generation
├── weather_workflow.json # n8n workflow export file (ready to import)
└── README.md             # Project documentation

```

---

## ⚙️ How It Works (Step-by-Step)

### 1. Request Signing & Submission (`index.html`)

When you submit a city (e.g., `New Delhi`) and user ID:

1. JavaScript converts the body `{ "city": "New Delhi", "userId": "test-user-1" }` into a string.
2. It generates an **HMAC-SHA256** hex signature using the shared secret.
3. It sends a `POST` request to the n8n webhook with custom headers:
* `Content-Type: application/json`
* `x-timestamp: <unix_timestamp>`
* `x-signature: <computed_hex_hash>`



### 2. Workflow Validation & Processing (`n8n`)

* **Signature Verification:** n8n computes its own HMAC hash of the payload using the shared secret and compares it with `x-signature`.
* *If mismatch:* Returns `401 Unauthorized`.


* **Timestamp Check:** Evaluates if `|Server Time - x-timestamp| > 300` seconds.
* *If expired:* Rejects the request.


* **Rate Limit Check:** Tracks `userId` request history.
* *If > 5 requests in 60s:* Returns `429 / Error`.


* **API Fetch & Format:** Calls WeatherAPI, assesses severity, formats an emoji-rich message, and responds:
```json
{
  "statusCode": 200,
  "severity": "Normal",
  "message": "🌤️ *Weather Alert - New Delhi*\n☁️ Condition: Clear\n🌡️ Temperature: 22°C (feels like 22°C)\n💧 Humidity: 45% | 💨 Wind: 8 km/h\n⚠️ Severity: *Normal*"
}

```



---

## 💻 Setup & Installation

### Step 1: Set Up n8n Workflow

1. Start your local n8n instance (`n8n start`).
2. Create a new workflow, click the top-right menu icon, and select **Import from File**.
3. Import `weather_workflow.json`.
4. Replace the WeatherAPI key in the **Weather API** HTTP Request node with your own API key from [WeatherAPI](https://www.google.com/search?q=https://www.weatherapi.com/) (or use the configured test key).
5. Ensure your Webhook path matches `weather-alert` and the Crypto node uses your shared secret.

### Step 2: Configure & Run Frontend

1. Open `index.html` in your favorite code editor.
2. Verify the `WEBHOOK_URL` points to your n8n webhook (default: `http://localhost:5678/webhook-test/weather-alert`).
3. Open `index.html` directly in your browser or serve it using a local server (e.g., Live Server in VS Code).
4. Enter a city and click **Send Signed JSON**.

---

## 🧪 Sample Payloads & Responses

#### Request (Sent via Fetch)

```json
// POST /webhook-test/weather-alert
// Headers:
// x-timestamp: 1712002800
// x-signature: 8c9826f03d52c6f1a83b...

{
  "city": "New Delhi",
  "userId": "test-user-1"
}

```

#### Success Response (Normal Severity)

```json
{
  "statusCode": 200,
  "severity": "Normal",
  "message": "🌤️ *Weather Alert - New Delhi*\n☁️ Condition: Sunny\n🌡️ Temperature: 24°C (feels like 24°C)\n💧 Humidity: 50% | 💨 Wind: 11 km/h\n⚠️ Severity: *Normal*"
}

```

#### Error Response (Signature Mismatch)

```json
{
  "statusCode": 401,
  "errorMessage": "Invalid Signature - UnAuthorized Access."
}

```
