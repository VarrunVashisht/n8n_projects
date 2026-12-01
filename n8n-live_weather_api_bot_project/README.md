# Live Weather Alert System (n8n + Web Trigger)

A secure, rate-limited webhook automation built with **n8n** and a lightweight **HTML/JS frontend**. It accepts city weather requests signed with HMAC-SHA256, validates request freshness and rate limits, fetches live weather data from WeatherAPI, classifies weather severity, and returns a formatted alert payload[cite: 1, 2, 3, 4, 5].

---

## 📸 Project Overview

### Frontend Trigger Form
A dark-themed web interface (`weather-city-form.html`) that signs incoming JSON payloads in the browser using the Web Crypto API (`HMAC-SHA256`) before sending them to the n8n webhook[cite: 3, 4].

![Webform Screenshot](Webform%20Screenshot.png)

### n8n Automation Workflow
The backend workflow (`workflow.json`) handles authentication, replay-attack protection, per-user rate limiting, API querying, and conditional severity routing[cite: 2, 5].

![Workflow Screenshot](Screenshot%20workflow.png)

### Sample JSON Response
Example output returned by the webhook for a standard weather condition (`Normal` severity)[cite: 1].

![Final Response Output](Screenshot%20final_response_output.png)

---

## 🛡️ Security & Validation Pipeline

Before calling the external weather API, every incoming `POST` request passes through four sequential validation gates[cite: 2, 5]:

| Step | Node Name | Purpose | Failure Response |
| :--- | :--- | :--- | :--- |
| **1** | **Signature Verification & Verify Signature** | Computes an HMAC-SHA256 hash of the JSON body and compares it against the `x-signature` header[cite: 5]. | `401 Unauthorized` (`Invalid Signature`)[cite: 5] |
| **2** | **Timestamp Check** | Ensures the `x-timestamp` header is within **±300 seconds (5 minutes)** of the server time to prevent replay attacks[cite: 5]. | Throws execution error (`Request Expired`)[cite: 5] |
| **3** | **Ratelimit Check** | Uses n8n global static data to restrict each `userId` to a maximum of **5 requests per minute**[cite: 5]. | Throws execution error (`Rate limit exceeded`)[cite: 5] |
| **4** | **IF City Exists** | Verifies that the `city` field in the JSON payload is present and non-empty[cite: 5]. | `400 Bad Request` (`City is Missing`)[cite: 5] |

---

## 🌡️ Weather Classification & Output

Once validated, the workflow queries `http://api.weatherapi.com/v1/current.json` and passes the result to the **Format Alert** code node, which categorizes conditions as follows[cite: 5]:

* **Hot (`🥵`)**: Temperature $\ge 35^\circ\text{C}$[cite: 5]
* **Cold (`🥶`)**: Temperature $\le 10^\circ\text{C}$[cite: 5]
* **Stormy (`⛈️`)**: Condition text includes `"thunder"`[cite: 5]
* **Normal (`🌤️`)**: All other standard weather conditions[cite: 5]

The workflow then routes the response through **If Severe** to either the **Severe Alert** or **Normal Severity** webhook response node, returning a `200 OK` JSON payload[cite: 1, 2, 5]:

```json
{
  "statusCode": 200,
  "severity": "Normal",
  "message": "🌤️ *Weather Alert - Melbourne*\n☁️ Condition: Overcast\n🌡️ Temperature: 24.1°C (feels like 21°C)\n💧 Humidity: 37% | 💨 Wind: 14.8 km/h\n⚠️ Severity: *Normal*"
}
```

---

## 🚀 Setup & Usage

1. **Import the n8n Workflow**
   * Open your n8n instance and import `workflow.json`[cite: 5].
   * Open the **Signature Verification** node and configure your **Crypto** credentials with your shared HMAC secret[cite: 5].
   * Open the **Weather API** node and replace the `key` query parameter with your own [WeatherAPI](https://www.weatherapi.com/) API key[cite: 5].
   * Activate the workflow (or click **Execute workflow** if using the `/webhook-test/` endpoint)[cite: 3, 5].

2. **Configure the Web Form**
   * Open `weather-city-form.html` in a code editor[cite: 3].
   * Update `WEBHOOK_URL` to match your n8n webhook URL (e.g., `http://localhost:5678/webhook-test/weather-alert`)[cite: 3].
   * Ensure `SECRET` matches the HMAC secret configured in your n8n Crypto credentials[cite: 3, 5].

3. **Run a Test**
   * Open `weather-city-form.html` in any modern web browser[cite: 3, 4].
   * Enter a **City** (e.g., `Melbourne` or `New Delhi`) and a **User ID**, then click **Send Signed JSON**[cite: 1, 3, 4].


## 🚀 Author:  Varrun Vashisht
