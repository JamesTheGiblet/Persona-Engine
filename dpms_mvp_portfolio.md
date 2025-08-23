# **DPMS - The Personality Blueprint** 🧠

**Preserve human personality through AI—locally and privately.**

## Concept & Code by James "The Giblet" Mavric

[](https://opensource.org/licenses/MIT)
[](https://www.python.org/downloads/)
[](https://ollama.ai)

-----

### **🎯 The Why**

This is my working proof-of-concept for how we can capture and model personality with AI—locally and privately.

This is not a finished product; it's the core blueprint. It's fully installable and working software that also serves as the foundation for bigger ideas. Think of it as the starting point for a system that can scale from personal self-reflection to professional use.

-----

### **✨ What You Get (The MVP)**

#### **Foundational Personality Capture**

* **Smart Prompts**: AI-powered question sets that adapt to your values and communication style.
* **Local Processing**: Everything runs on your machine using Ollama.
* **Privacy First**: Your data doesn't leave your computer. Ever.
* **Basic Insights**: A raw personality trait analysis and a breakdown of your communication patterns.

#### **Technical Foundation**

* **Modular Architecture**: The code is clean and built to be extended.
* **Local Storage**: Your data is stored in an encrypted SQLite database.
* **Web Interface**: A simple Streamlit UI gets you up and running fast.

#### **🔒 Privacy & Security**

Your data never leaves your machine. Full stop. It's stored in a local, encrypted SQLite database with zero cloud dependencies. The code is open source, so you can see for yourself.

-----

### **Quick Start**

### **Prerequisites**

* Python 3.11+
* 8GB+ RAM (16GB recommended)
* Modern CPU with decent performance

### **Installation**

```bash
# Clone the repository
git clone https://github.com/dpms/dpms-mvp.git
cd dpms-mvp

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Install Ollama and pull model
curl -fsSL https://ollama.ai/install.sh | sh
ollama pull llama3:8b

# Initialize database
python scripts/init_db.py

# Launch application
streamlit run app.py
```

-----

### **How It Works**

This isn't magic. It's a pipeline:

1. **Question Generation** — Smart, psychologically informed prompts adapt to your responses.
2. **Response Analysis** — NLP models analyze linguistic and communication patterns.
3. **Personality Modeling** — Generates insights into traits, values, and styles.
4. **Local Deployment** — The whole thing runs privately on your machine.

-----

### **What's Missing (MVP Scope)**

This MVP is a barebones, working prototype. We're only focused on the core proof-of-concept. Things like:

* Conversational AI persona simulation
* Tracking personality changes over time
* Analysis of voice or video
* Professional reports or team modeling

These capabilities are just part of the bigger **concept extensions**:

* 🌱 **Lite** → Enhanced self-reflection and persona simulation.
* ⚡ **Pro** → Professional-grade tools and client management.
* 🏰 **Enterprise** → Organizational analysis and cultural modeling.

-----

### **Why This Exists**

Why does this exist? Because most AI is generic and lives in a black box in the cloud. Personality fine-tuning is expensive and compromises privacy.

This MVP proves that a local-first, privacy-driven AI for personality is not only possible, but it's the only honest way to do it. It balances solid engineering with a real, viable vision.

-----

This is both a prototype and a portfolio piece—demonstrating practical engineering skills and imaginative system design for the future of AI-powered personality modeling. (And I'm happy to talk about it.)
