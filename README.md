<<<<<<< HEAD
# 🤖 LLM-Powered Automated Data Preprocessing System

> **AutoEDA Pro** — An intelligent, multi-agent pipeline that automatically performs Exploratory Data Analysis (EDA), data cleaning, visualization, and generates professional AI-written reports — all from a single file upload.

---

## 📌 Overview

AutoEDA Pro is a Streamlit-based web application that uses a **LangGraph multi-agent pipeline** powered by a locally running **Mistral 7B LLM (via Ollama)** to automate the full data preprocessing and analysis workflow. Upload a dataset and the system handles everything: loading, visualizing, analyzing, cleaning, and summarizing — with zero manual effort.

---

## 🏗️ Architecture

```
User Upload (CSV / XLSX / Parquet / ORC)
        │
        ▼
┌─────────────────────────────────────────────┐
│              MASTER AGENT                   │
│         (LangGraph StateGraph)              │
│                                             │
│  1. load_data_node   → Load & standardize   │
│  2. visualization_node → Generate plots     │
│  3. eda_node         → Deep EDA analysis    │
│  4. preprocess_node  → Clean the data       │
│  5. summarize_node   → LLM writes report    │
└─────────────────────────────────────────────┘
        │
        ▼
   Streamlit UI
 (Raw Data | Plots | AI Report | Cleaned Data)
```

The pipeline is composed of a **Master Agent** that orchestrates three **Slave Agents**:

| Agent | File | Responsibility |
|---|---|---|
| EDA Agent | `Agents/EDA_agent.py` | Statistical analysis, correlation, outliers, normality tests |
| Visualization Agent | `Agents/Visualization_agent.py` | Generates and saves chart PNGs |
| Data Cleaning Agent | `Agents/Data_Clean_agent.py` | Imputation, encoding, deduplication |
| LLM Summary Agent | `Master_agent.py` | Invokes Mistral to write the final EDA report |

---

## ✨ Features

- **Multi-format ingestion** — Supports CSV, Excel (`.xlsx`/`.xls`), Parquet, and ORC files
- **Automated column standardization** — Strips whitespace, lowercases, replaces spaces/hyphens with underscores
- **Deep EDA** — Overview, numeric & categorical summaries, distribution/normality tests, missing value patterns, outlier severity (IQR), correlation matrix, and highly correlated feature pairs
- **Auto Visualizations** — Correlation heatmap, histogram, boxplot, categorical bar chart, and scatter plot for the most correlated numeric pair
- **Intelligent Data Cleaning** — Skew-aware numeric imputation (mean vs median), mode-fill for categoricals, smart categorical encoding (One-Hot for low-cardinality ≤10, label encoding otherwise)
- **LLM-Generated Report** — Mistral 7B produces a 500+ word structured EDA report with 9 sections covering executive summary, data quality, feature engineering, modeling readiness, and business recommendations
- **Downloadable Outputs** — Cleaned CSV and the AI report are both downloadable from the UI
- **Fully local & private** — LLM runs via Ollama on your machine; no data leaves your environment

---

## 🖥️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend / UI | Streamlit |
| Agent Orchestration | LangGraph (`StateGraph`) |
| LLM | Mistral 7B Instruct Q4_K_M via Ollama |
| LLM Client | LangChain (`ChatOllama`) |
| Data Processing | Pandas, NumPy, Scikit-learn |
| Visualization | Matplotlib, Seaborn |
| File Support | OpenPyXL, PyArrow, PDFPlumber |
| Statistics | SciPy (`normaltest`) |

---

## 📂 Project Structure

```
LLM-Powered-Automated-Data-Preprocessing-System/
│
├── app.py                      # Streamlit UI entry point
├── Master_agent.py             # LangGraph pipeline + LLM summarizer
│
├── Agents/
│   ├── EDA_agent.py            # Exploratory Data Analysis logic
│   ├── Visualization_agent.py  # Chart generation (saves to /visualizations)
│   └── Data_Clean_agent.py     # Preprocessing & encoding
│
├── visualizations/             # Auto-generated chart PNGs
│   ├── correlation_heatmap.png
│   ├── histogram_*.png
│   ├── boxplot_*.png
│   ├── bar_*.png
│   └── scatter_*.png
│
├── Global Superstore.xlsx      # Sample dataset
├── data.csv                    # Sample dataset
├── requirements.txt            # Python dependencies
└── flow of project.png         # Architecture diagram
```

---

## ⚙️ Installation & Setup

### Prerequisites

- Python 3.10+
- [Ollama](https://ollama.com/) installed and running locally

### 1. Clone the Repository

```bash
git clone https://github.com/adi18O3/LLM-Powered-Automated-Data-Preprocessing-System.git
cd LLM-Powered-Automated-Data-Preprocessing-System
```

### 2. Install Python Dependencies

```bash
pip install -r requirements.txt
```

### 3. Pull the Mistral Model via Ollama

```bash
ollama pull mistral:7b-instruct-q4_K_M
```

Make sure the Ollama server is running before starting the app:

```bash
ollama serve
```

### 4. Run the Application

```bash
streamlit run app.py
```

Open your browser at `http://localhost:8501`.

---

## 🚀 Usage

1. **Upload a dataset** — Drag and drop a `.csv`, `.xlsx`, `.parquet`, or `.orc` file
2. **Click "🚀 Start Analysis"** — The multi-agent pipeline runs automatically
3. **Review the results:**
   - 📄 **Original Data** — Preview your raw dataset with dtype and missing value stats
   - 📊 **Visualizations** — 5 auto-generated charts displayed in a 3-column grid
   - 🤖 **AI Report** — Full Mistral-generated EDA report with 9 structured sections
   - ✅ **Cleaned Data** — Preprocessed DataFrame with row/column metrics
4. **Export** — Download the cleaned CSV or the AI report as a `.txt` file
5. **Reset** — Click "🔄 New Analysis" to start fresh

---

## 🧠 Agent Details

### EDA Agent (`EDA_agent.py`)

Performs 8 types of analysis:

- **Overview** — dtype, null count, null %, unique values per column
- **Numeric Summary** — mean, std, min/max, variance, skewness, kurtosis
- **Categorical Summary** — cardinality classification, entropy, most frequent value
- **Distribution Analysis** — D'Agostino-Pearson normality test per numeric column
- **Missing Pattern** — per-column missing count and percentage
- **Outlier Severity** — IQR-based outlier count and percentage
- **Correlation Matrix** — Pearson correlation for all numeric columns
- **Health Report** — Automated alerts for duplicates, high missingness, small dataset size

### Visualization Agent (`Visualization_agent.py`)

Generates and saves 5 charts to the `visualizations/` folder:

1. Correlation Heatmap (all numeric columns)
2. Histogram + KDE (first numeric column)
3. Boxplot (first numeric column)
4. Bar Chart (top 10 values of first categorical column)
5. Scatter Plot (most correlated numeric pair)

### Data Cleaning Agent (`Data_Clean_agent.py`)

- Drops fully empty rows
- **Skew-aware numeric imputation**: uses median if `|skew| > 1` or outliers detected, otherwise uses mean
- **Mode imputation** for categorical columns
- **Categorical encoding**: One-Hot Encoding for ≤10 unique values; Label Encoding for high-cardinality columns

### LLM Summarizer (`Master_agent.py` — `summarize_node`)

Feeds a compact EDA snapshot (shape, duplicates, constant cols, high-missing cols, top correlated pairs, outlier summary, health alerts) to **Mistral 7B** with a structured prompt that enforces a 9-section, 500+ word professional report covering executive summary through business recommendations.

---

## 📦 Requirements

```
streamlit
pandas
langchain
langgraph
ollama
openpyxl
scikit-learn
numpy
langchain-community
matplotlib
seaborn
pyarrow
pdfplumber
scipy
```

Install all with:

```bash
pip install -r requirements.txt
```

---

## 🔧 Configuration

The LLM is configured in `Master_agent.py`:

```python
llm = ChatOllama(
    model="mistral:7b-instruct-q4_K_M",
    temperature=0.2,
    num_ctx=1024,    # Context window (adjust for longer reports)
    num_thread=6     # CPU threads (tune to your hardware)
)
```

To use a different Ollama model, change the `model` parameter and pull it first with `ollama pull <model-name>`.

---

## 📊 Sample Dataset

The repository includes two sample datasets to try out immediately:

- **`Global Superstore.xlsx`** — Retail orders dataset with sales, profit, and shipping data
- **`data.csv`** — General-purpose tabular dataset for quick testing

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add your feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## 📄 License

This project is open-source. See the repository for license details.

---

## 👤 Author

**Aditya** — [@adi18O3](https://github.com/adi18O3)

---

*Built with LangGraph, Ollama, and Streamlit.*
