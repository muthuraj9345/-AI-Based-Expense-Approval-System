# 💰 AI-Based Expense Approval System

## 📌 Project Overview

The AI-Based Expense Approval System is an intelligent expense management application developed using Python, LangGraph, LangChain, and Ollama.

The system analyzes employee expenses using an AI language model and automates the approval workflow based on expense amounts.

For expenses above ₹500, the system requests human approval before completing the process.

## 🎯 Features

- Employee expense details collection.
- AI-based expense analysis.
- Automatic approval for expenses up to ₹500.
- Human-in-the-loop approval for expenses above ₹500.
- Expense approval and rejection workflow.
- LangGraph-based workflow management.
- LangSmith execution tracing and monitoring.
- Input validation for expense amounts.

## 🛠️ Technologies Used

- Python
- LangChain
- LangGraph
- Ollama
- Llama 3.2 (1B)
- LangSmith

## ⚙️ Workflow

1. Employee enters name, expense description, and amount.
2. AI analyzes the expense.
3. If the expense is ₹500 or below, it gets automatically approved.
4. If the expense exceeds ₹500, human approval is requested.
5. The human can approve or reject the expense.
6. The system displays the final status.

## 📂 Project Structure

```text
Expense-Approval-System/
│
├── Expense-Approval-System.py
├── requirements.txt
├── .env.example
└── README.md
```

## 🚀 Installation

### Step 1: Clone Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Install Dependencies

```bash
pip install langchain-ollama langgraph langchain-core
```

### Step 3: Configure Ollama

Install Ollama and download the model:

```bash
ollama pull llama3.2:1b
```

### Step 4: Configure LangSmith

Set the following environment variables:

```text
LANGSMITH_API_KEY=your_api_key
LANGSMITH_TRACING=true
LANGSMITH_PROJECT=Expense-Approval-System
LANGSMITH_AGENT_ID=your_agent_id
LANGSMITH_AGENT_ENVIRONMENT=development
```

### Step 5: Run Application

```bash
python Expense-Approval-System.py
```

## 💡 Example

**Input:**
- Employee: Muthu
- Description: Travel Expenses
- Amount: ₹1000

**Output:**
- AI Expense Analysis
- Human Approval Required
- Final Status: Expense approved / rejected

## 📈 Future Enhancements

- Web-based dashboard.
- Database integration.
- Expense history tracking.
- Employee authentication.
- PDF expense report generation.

## 👨‍💻 Author

Muthu Raj

GitHub: https://github.com/muthuraj9345
