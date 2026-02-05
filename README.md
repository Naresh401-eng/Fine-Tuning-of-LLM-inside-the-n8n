# Fine-Tuning-of-LLM-inside-the-n8n
Automated MLOps pipeline built in n8n. Orchestrates the end-to-end lifecycle of LLM fine-tuning: collects training data, validates JSONL formats, uploads to provider APIs (OpenAI/Azure), and triggers training jobs without manual CLI intervention.
# 🧠 Automated LLM Fine-Tuning Pipeline (n8n)

![n8n](https://img.shields.io/badge/Orchestrator-n8n-FF6D5A?style=for-the-badge&logo=n8n)
![OpenAI](https://img.shields.io/badge/Training_Target-OpenAI_GPT-412991?style=for-the-badge&logo=openai)
![JSONL](https://img.shields.io/badge/Data_Format-JSONL-000000?style=for-the-badge)

> **A "No-Code MLOps" workflow that automates the fine-tuning process. It ingests raw data, formats it into valid JSONL training pairs, uploads it to the AI provider, and triggers the fine-tuning job programmatically.**

---

## 📖 The Problem
Fine-tuning an LLM usually involves a lot of manual "grunt work":
1.  Exporting data from a database/CSV.
2.  Writing Python scripts to convert it to `{"messages": []}` JSONL format.
3.  Manually running CLI commands to upload files and start jobs.
4.  Constantly checking the dashboard to see if it finished.

## 💡 The Solution
This n8n workflow automates the entire loop. You point it at a data source (Google Sheet, Database, or Hubspot), and it handles the rest.

### 🚀 Key Features
* **Data Normalization:** Automatically maps raw inputs (e.g., Support Ticket + Resolution) into the required Chat Format (`System`, `User`, `Assistant`).
* **Validation Gate:** Checks token counts and JSON integrity before uploading to prevent failed jobs.
* **API Orchestration:** Uses HTTP Request nodes to interact directly with OpenAI/Azure/TogetherAI fine-tuning endpoints.
* **Status Polling:** Monitors the job status and notifies you via Slack/Email when the new model is ready to use.

---

## 🏗️ Architecture

The pipeline consists of 5 core stages:

1.  **Ingest:** Pulls "Good" examples from your source (e.g., starred rows in a Google Sheet).
2.  **Transform:** A Code Node converts rows into the strict JSONL structure required by the model provider.
3.  **Aggregate & Upload:** Compiles the dataset into a binary file and uploads it via POST request.
4.  **Train:** Triggers the fine-tuning job (e.g., `POST /v1/fine_tuning/jobs`).
5.  **Notify:** Sends the new `model_id` to your team channel upon completion.

![Workflow Diagram](<img width="1259" height="678" alt="Screenshot 2026-01-12 164846" src="https://github.com/user-attachments/assets/2e1a9581-a1db-4867-b216-dc988421aa2b" />
)


---

## 🛠️ How to Use

### Prerequisites
* **n8n Instance** (Self-hosted or Cloud).
* **Training Data:** A source containing Input (Prompt) and Output (Completion) examples.
* **API Key:** OpenAI (or other provider) API Key.

### Setup Instructions
1.  **Import the Workflow:** Download the `.json` file from this repo and import it into n8n.
2.  **Configure Credentials:** Add your OpenAI API Header (`Authorization: Bearer sk-...`).
3.  **Map Your Data:** In the first "Set" node, map your incoming data fields to `user_message` and `assistant_response`.
4.  **Run:** Click execute. The workflow will output your new custom model ID.

---

## 💻 Sample Data Structure
The workflow automatically converts your flat data into this structure:

```json
{"messages": [{"role": "system", "content": "You are a helpful support agent."}, {"role": "user", "content": "How do I reset my password?"}, {"role": "assistant", "content": "Go to settings > security > reset."}]}
{"messages": [{"role": "system", "content": "You are a helpful support agent."}, {"role": "user", "content": "Where is my order?"}, {"role": "assistant", "content": "Please provide your order ID."}]}
