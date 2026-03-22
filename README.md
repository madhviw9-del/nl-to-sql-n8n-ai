# Natural Language to SQL Query Engine (n8n + AI)
An automation system that converts natural language queries into SQL using n8n workflows and AI integration. This allows users to interact with databases without writing SQL queries manually.

## 🚀 Features
* Convert plain English queries into SQL
* Automated query execution on database
* Web-based interface for user input
* Structured result output
* Safe query execution (only SELECT queries allowed)

## ⚙️ Technologies Used

* n8n (workflow automation)
* AI / LLM (Groq - LLaMA 3.1)
* PostgreSQL
* Webhooks (API handling)

## 🔄 Workflow Architecture
This project consists of two interconnected workflows:

* **nl-to-sql-main.json**

  * Handles user query processing
  * Converts natural language to SQL using AI
  * Executes SQL query on database
  * Returns results

* **nl-to-sql-ui.json**

  * Provides a web interface
  * Accepts user input
  * Displays query results in table format

## ▶️ How to Use
1. Import both JSON files into n8n
2. Configure required credentials:

   * Groq API key
   * PostgreSQL database connection
3. Activate the workflows
4. Open the UI webhook URL in browser
5. Enter a query in natural language

## 📂 Files
* `nl-to-sql-main.json` → Core workflow logic
* `nl-to-sql-ui.json` → User interface workflow

## 📌 Project Purpose
Built to simplify database interaction by allowing users to query databases using natural language through automation and AI.

<img width="1899" height="1024" alt="screencapture-localhost-5678-workflow-VSPPoWYrFhr6Ii32-2026-03-22-20_44_18" src="https://github.com/user-attachments/assets/88e973f2-05f1-4255-af28-6b71e69ebc0e" />





