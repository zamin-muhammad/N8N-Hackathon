# Company Name Style Guide Compliance Checker (Hybrid Regex + AI)

This **n8n workflow** automates the standardization of company names. It uses a **hybrid architecture** combining deterministic Regex rules for speed/cost-efficiency and Google Gemini AI for semantic consistency and complex edge cases.

It ingests messy CSV or XLSX files, identifies the company name column automatically, normalizes the names against a corporate style guide, and returns an Excel report with the corrected names and compliance metadata.

## 🚀 Key Features

*   **Dual Mode Architecture:**
    *   **⚡ Quick Mode:** Runs 9+ deterministic regex rules (zero API cost, instant).
    *   **🧠 Deep Mode:** Deduplicates data, then uses Google Gemini to audit the list for consistency and override regex errors if necessary.
*   **Smart Column Detection:** Automatically detects the company name column using keyword scoring and content heuristics (works on `Company`, `Organization`, `Entity Name`, etc.).
*   **Intelligent Logic:**
    *   **Regex Layer:** Handles capitalization, legal suffixes (`Inc.`, `LLC`), punctuation, and 45+ informal brand mappings (e.g., `Google` → `Alphabet Inc.`).
    *   **AI Layer (The Final Auditor):** The AI reviews the Regex suggestions. If Regex is wrong, AI overrides it. If Regex missed something, AI catches it.
*   **Non-Destructive Output:** Returns a downloadable XLSX file containing **all original columns** plus new columns: `_Corrected Name`, `_Compliant`, `_Violations`, `_Confidence`, and `_Method`.

---

## 🛠️ Workflow Architecture

1.  **Ingest:** Receives file via Webhook (POST).
2.  **Detect:** Analyzes headers and content to find the "Company Name" column.
3.  **Pre-Process:** Runs deterministic rules (Capitalization, Suffixes, Known Brands).
4.  **Route (`Quick` vs `Deep`):**
    *   *Quick Path:* Finalizes based on Regex results.
    *   *Deep Path:* Deduplicates names → Sends to Gemini → Rehydrates results.
5.  **Reconstruct:** Merges corrections back into the original file structure.
6.  **Output:** Returns binary `.xlsx` file.

---

## 📋 Prerequisites

*   **n8n:** Version 1.0+ recommended.
*   **Google Cloud API Key:** Enabled for **Gemini API** (specifically `gemini-2.5-flash` or similar).

---

## ⚙️ Setup Instructions

1.  **Import Workflow:**
    *   Copy the workflow JSON.
    *   In n8n, go to **Workflows** → **Add Workflow** → **Import from JSON**.
2.  **Configure Credentials:**
    *   Open the **Gemini Style Checker** node.
    *   Create a new credential for **Google Gemini(PaLM) API**.
    *   Paste your API Key.
3.  **Activate:**
    *   Toggle the workflow to **Active**.

---

## 📡 Usage

The workflow exposes a `POST` webhook. You can trigger it using Postman, cURL, or a frontend form.

### Endpoint
`POST <YOUR_N8N_WEBHOOK_URL>/style-guide-check`

### Query Parameters
| Parameter | Value | Description |
| :--- | :--- | :--- |
| `mode` | `quick` | **Default.** Regex only. Fast, free. |
| `mode` | `deep` | Regex + AI. Slower, higher accuracy. |

### cURL Example

```bash
# Quick Mode (Regex Only)
curl -X POST "https://your-n8n-instance.com/webhook/style-guide-check?mode=quick" \
  -H "Content-Type: text/csv" \
  --data-binary "@my_crm_export.csv" --output report.xlsx

# Deep Mode (AI Consistency Check)
curl -X POST "https://your-n8n-instance.com/webhook/style-guide-check?mode=deep" \
  -H "Content-Type: text/csv" \
  --data-binary "@my_crm_export.csv" --output report.xlsx
```

---

## 🧪 Included Test Data

This workflow works best when tested against realistic messy data. We have designed three distinct scenarios (included in the `samples/` folder if you are distributing this):

### 1. Legacy Vendor Export (`legacy_vendor_master_export.csv`)
*   **Scenario:** Old ERP data migration.
*   **Challenges:** Subsidiary mappings (`Google` → `Alphabet`), Brand vs Legal names (`Coca Cola` → `The Coca-Cola Company`), clerical errors (`Procter and Gamble`).

### 2. M&A Target List (`target_acquisition_list_Q3.csv`)
*   **Scenario:** CRM data entered by rushing sales reps.
*   **Challenges:** All-caps (`ORACLE`), Domain names (`airbnb.com`), Punctuation errors inside quotes.

### 3. Conference Attendees (`conference_attendee_export_2024.csv`)
*   **Scenario:** User-Generated Content (UGC).
*   **Challenges:** Lazy lowercase (`ibm`, `dell`), Product names used as company names (`WhatsApp`, `YouTube`), International entities (`Spotify AB`, `SAP SE`).

---

## 🔧 Customization

### Adding/Editing Regex Rules
Open the **Apply Regex Rules** Code node. You can modify:
*   `knownAllCaps`: List of brands allowed to be ALL CAPS (e.g., BMW, IBM).
*   `informalMap`: The dictionary mapping brands to parents (e.g., `'instagram': 'Meta Platforms, Inc.'`).
*   `suffix` rules: Add new country-specific suffixes (GmbH, Pty Ltd, etc.).

### Modifying the AI Prompt
Open the **Build Consistency Prompt** Code node.
*   The prompt is engineered to treat the AI as an **Auditor**.
*   It is instructed to **override** regex suggestions only if they are factually incorrect.

---

## 📊 Output Format

The workflow returns an Excel file with the original data preserved, plus these appended columns:

| Column | Description |
| :--- | :--- |
| **_Corrected Name** | The final standardized name. |
| **_Compliant** | `YES` or `NO`. |
| **_Violations** | List of specific issues found (e.g., "MISSING SUFFIX", "AI Override"). |
| **_Confidence** | `High`, `Medium`, or `Low`. |
| **_Method** | `regex` (Rule-based fix), `ai` (AI override/fix), or `pass` (No issues). |

---

## 📄 License
This workflow is open-source. Feel free to modify and use it for personal or commercial projects.