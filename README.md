🧠 LLM-Powered Automated Data Analysis System (Multi-Agent)

An end-to-end AI data analyst pipeline that automatically cleans data, performs EDA, and generates visualizations using a multi-agent architecture built with Python and Streamlit.

This project simulates how an AI assistant can automate the workflow of a data analyst.

🚀 Features

📂 Upload CSV/Excel datasets

🧹 Automated data cleaning

📊 Automated EDA (Exploratory Data Analysis)

📈 Auto-generated visualizations

🧠 Multi-agent pipeline architecture

🖥️ Streamlit interactive UI

🔌 LLM-ready architecture (can integrate GPT insights)

🏗️ Architecture
User Upload
   ↓
Streamlit UI
   ↓
Master Agent (Orchestrator)
   ↓
 ┌──────────┬───────────┬───────────┐
 ▼          ▼           ▼
Data       EDA       Visualization
Clean      Agent        Agent
Agent
   ↓
Results + Charts

📁 Project Structure
project/
│
├── app.py
├── Master_agent.py
│
├── Agents/
│   ├── Data_Clean_agent.py
│   ├── EDA_agent.py
│   └── Visualization_agent.py
│
├── visualizations/
├── dataset.xlsx
└── requirements.txt

⚙️ How It Works

User uploads dataset via Streamlit UI

Master agent orchestrates pipeline

Data cleaning agent handles nulls, duplicates

EDA agent generates statistics & summaries

Visualization agent creates charts

Results returned to UI and saved

🧪 Tech Stack

Python

Pandas

Matplotlib / Seaborn

Streamlit

Multi-Agent Architecture

(Optional) OpenAI / LLM integration

🛠️ Installation
1️⃣ Clone repo
git clone https://github.com/yourusername/llm-data-analysis-agent.git
cd llm-data-analysis-agent

2️⃣ Create virtual environment
python -m venv venv
venv\Scripts\activate   # Windows

3️⃣ Install dependencies
pip install -r requirements.txt

▶️ Run Project
streamlit run app.py


Open in browser:

http://localhost:8501

📊 Example Workflow

Upload dataset

Click run

View:

Cleaned data

EDA summary

Visualizations

Charts are saved inside:

/visualizations/

🧠 Why This Project?

This project demonstrates:

Data pipeline design

Multi-agent systems

Automated EDA

Streamlit app deployment

LLM-ready architecture

Perfect for:

Data Analyst portfolio

Data Engineer portfolio

AI Engineer portfolio

💡 Future Improvements

Add GPT-based insights

Add SQL query support

Add ML model training

Add chatbot interface

Add Docker deployment

Add AWS deployment

Add Plotly interactive charts

🎯 Use Cases

Automated EDA tool

AI data analyst assistant

Interview portfolio project

Data pipeline demo

LLM agent system demo

🧑‍💻 Author

Aditya Sharma
Data Analyst / Data Engineer / AI Enthusiast
