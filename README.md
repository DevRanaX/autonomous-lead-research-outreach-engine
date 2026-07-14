# 🚀 Autonomous Lead Research & Personalized Outreach Engine (n8n + Llama 3.3)

An enterprise-grade, fully automated outbound sales and lead personalization engine orchestrated on **n8n**. The system features a modern frontend form interface to ingest leads, logs them instantly to a central database, uses advanced **LangChain Agents paired with Llama 3.3 70B (via Groq)** to perform real-time personalization, dispatches human-like emails via Gmail, and synchronizes execution states dynamically back into Airtable.

---

## 💡 Key Features

* **Sleek Frontend Ingestion:** Built-in **n8n Form Trigger** dynamically captures lead names, corporate emails, company profiles, targeted industries, and specific pain points/goals.
* **Central Database Ledger:** Seamlessly logs raw data fields into **Airtable** as a unique record entry set to a default state.
* **Hyper-Personalized AI Engine:** Utilizes the advanced **Llama-3.3-70b-versatile model via Groq** to perform automated pain-point analysis and generate context-aware B2B email scripts.
* **Smart Parsing & Delivery Engine:** Uses native JavaScript string-splitting syntax to extract the exact generated `SUBJECT` and `BODY` block segments, routing them cleanly via **Gmail API**.
* **Closed-Loop Synchronization:** Updates the original **Airtable** row string reference instantly, changing status states to `Emailed` and saving the final text log for historical reference.

---

## 🛠️ System Architecture

```text
  [n8n Form Submission] 
            │
    [Airtable: Create] 
            │
     [AI Agent Node]    <--- (Powered by Groq: Llama 3.3 70B)
            │
    [Gmail: Send Pitch] <--- (Automated Sub-String Parsing)
            │
    [Airtable: Update]  <--- (Status Set to 'Emailed')
```
## 📦 How to Deploy

### 1. Prerequisites
* **n8n Instance** (v1.0+ recommended) with active execution capabilities.  
* **Airtable Base & Personal Access Token** containing tables mapped with `Full Name`, `Business Email`, `Company Name`, `Target Industry`, `Goal`, `Status`, and `Generated Pitch` text keys.  
* **Groq API Cloud Key** with explicit inference access to the `llama-3.3-70b-versatile` LLM infrastructure.  
* **Gmail Account Integration** configured over secure OAuth2 web credential vaults.  

### 2. Import Workflow
1. **Download** the `Autonomous_Lead_Research_Outreach_Engine.json` blueprint file from this repository.
2. **Log into** your central n8n developer workspace dashboard.
3. **Access** the top-right options menu icon and select **Import from File**.
4. **Upload** your downloaded JSON file asset.
5. **Link** your local pre-saved **Airtable**, **Groq**, and **Gmail API** credentials to their respective nodes.  
6. **Click Save** and toggle the execution active switch to **Active**!  

---

## 🧑‍💻 Built With

* **n8n** - Advanced Visual Workflow & Complex Expression Logic Node Architecture.
* **LangChain Integration (n8n Ecosystem)** - Prompt-isolated structural agent layers.
* **Groq Cloud API** - Ultra low-latency Llama inference deployment infrastructure.
* **Airtable API** - Cloud relational database layer for state logging.
* **Gmail API** - OAuth2-authenticated programmatic outreach layer.
