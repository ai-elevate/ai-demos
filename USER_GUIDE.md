# Salesforce AI Demos - User Guide

## Overview

This repository contains a comprehensive suite of **AI-powered Salesforce demonstrations** showcasing how generative AI can transform various aspects of the Salesforce platform. The demos include interactive notebooks, standalone HTML presentations, and backend services.

---

## 📁 Repository Structure

```
salesforce/
├── src/                           # Source code and main notebooks
│   ├── *.ipynb                   # Jupyter notebooks (primary demos)
│   ├── *_server.py               # Flask API servers for interactive demos
│   └── rag_backend/              # RAG (Retrieval Augmented Generation) backend
│       ├── api_server.py         # API server for RAG system
│       ├── vector_db.py          # ChromaDB vector database
│       ├── mock_data_generator.py # Generate mock Salesforce data
│       └── revenue_data.json     # Generated mock data
├── slides/                        # Standalone HTML presentation demos
│   └── *.html                    # Interactive browser-based demos
├── *.ipynb                       # Root-level notebooks (executed versions)
├── *.html                        # Root-level presentations
└── requirements.txt              # Python dependencies
```

### Key Folders:

- **`src/`**: Contains the source Jupyter notebooks and Python servers that power the demos
- **`slides/`**: Standalone HTML demos that can be opened directly in a browser
- **Root**: Contains executed notebook versions and main presentation files

---

## 🚀 Quick Start

### Prerequisites

1. **Python 3.8+** installed
2. **Virtual environment** (recommended)
3. **Modern web browser** (Chrome, Firefox, Safari, or Edge)

### Installation

```bash
# 1. Clone or navigate to the repository
cd /path/to/salesforce

# 2. Create and activate virtual environment
python -m venv .venv
source .venv/bin/activate  # On macOS/Linux
# OR
.venv\Scripts\activate     # On Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Set up OpenAI API key (for demos that use GPT)
export OPENAI_API_KEY='your-api-key-here'  # macOS/Linux
# OR
set OPENAI_API_KEY=your-api-key-here       # Windows
```

---

## 📚 Available Demos

### 1. **AI Revenue Intelligence System** 🎯
**Location:** `src/salesforce_ai_revenue_intelligence.ipynb`

**What it does:**
- Analyzes sales opportunities and predicts close probability using ML
- Generates AI-powered insights and recommendations for each deal
- Identifies at-risk deals with explanations
- Creates revenue forecasts with confidence intervals
- Provides competitive intelligence and win/loss analysis

**How to run:**
```bash
# Option A: Launch Jupyter Notebook
jupyter notebook src/salesforce_ai_revenue_intelligence.ipynb

# Option B: View the standalone demo
open slides/ai_revenue_intelligence_demo.html
```

**Features:**
- Machine learning model for deal scoring (95%+ accuracy)
- Interactive dashboards with Plotly visualizations
- Account-level health analysis
- Sales team performance matrix
- Executive AI summary with actionable recommendations

---

### 2. **Contract Summarization & Field Extraction** 📄
**Location:** `src/contract_summarization.ipynb` or root `contract_summarization_executed.ipynb`

**What it does:**
- Extracts structured fields from PDF contracts using GPT-4
- Validates extracted data against JSON schemas
- Identifies risk flags and unusual contract terms
- Maps data to Salesforce Custom Objects

**How to run:**
```bash
# Option A: Open notebook
jupyter notebook contract_summarization_executed.ipynb

# Option B: Run the backend server
python src/contract_demo_server.py
# Then open: http://localhost:8000

# Option C: View standalone demo
open slides/contract_summarization_demo.html
```

**Supported contract types:**
- Master Services Agreements (MSA)
- Statements of Work (SOW)
- Amendments
- Order Forms

---

### 3. **Lead/Opportunity Intelligence** 🔍
**Location:** `src/lead_opportunity_intelligence.ipynb` or root `lead_opportunity_intelligence_executed.ipynb`

**What it does:**
- Analyzes lead engagement and activity history
- Extracts buying signals from conversations
- Tracks sentiment trends over time
- Generates next-best-action recommendations

**How to run:**
```bash
# Option A: Open notebook
jupyter notebook lead_opportunity_intelligence_executed.ipynb

# Option B: Run the API server
python src/opportunity_intelligence_server.py
# Server runs on: http://localhost:5001

# Option C: View standalone demo
open slides/lead_opportunity_intelligence_demo.html
```

**Key features:**
- Engagement metrics calculation
- Buying signal detection
- Sentiment trend analysis
- Deal health scoring

---

### 4. **RAG-Powered Agent Assist** 🤖
**Location:** `src/agent_assist_rag_salesforce.ipynb`

**What it does:**
- Vector database-powered semantic search over Salesforce data
- Natural language queries about pipeline and deals
- AI-generated responses based on retrieved context
- Interactive Q&A system

**How to run:**
```bash
# 1. Generate mock data
cd src/rag_backend
python mock_data_generator.py

# 2. Start the RAG API server
python api_server.py
# Server runs on: http://localhost:5000

# 3. Open the notebook to explore
jupyter notebook src/agent_assist_rag_salesforce.ipynb

# OR view the demo
open slides/rag_agent_assist_demo.html
```

**Technical stack:**
- ChromaDB for vector storage
- sentence-transformers for embeddings
- Flask API for serving queries

---

### 5. **Sales Email Generator** ✉️
**Location:** `src/sales_email_generator.ipynb`

**What it does:**
- Generates personalized follow-up emails using AI
- Analyzes tone and sentiment
- Suggests improvements and talking points
- Context-aware based on deal stage and history

**How to run:**
```bash
jupyter notebook src/sales_email_generator.ipynb

# OR view standalone demo
open slides/sales_email_generator_demo.html
```

---

### 6. **AI Code Assistant** 💻
**Location:** `src/ai_code_assistant.ipynb`

**What it does:**
- AI-powered Apex code generation
- Code review and optimization suggestions
- Unit test generation
- Documentation generation

**How to run:**
```bash
jupyter notebook src/ai_code_assistant.ipynb

# OR view demo
open slides/ai_code_assistant_demo.html
```

---

### 7. **AI Boilerplate Generator** 🏗️
**Location:** `src/ai_boilerplate_generator.ipynb`

**What it does:**
- Generates complete Salesforce projects from descriptions
- Creates Lightning Web Components (LWC)
- Generates Apex classes, triggers, and tests
- Produces metadata and configuration files

**How to run:**
```bash
jupyter notebook src/ai_boilerplate_generator.ipynb

# OR view demo
open slides/ai_boilerplate_generator_demo.html
```

---

### 8. **AI Integration Guide** 📘
**Location:** `src/ai_integration_guide.ipynb`

**What it does:**
- Step-by-step guide for integrating AI into Salesforce
- Before/after code comparisons
- Best practices and patterns
- Architecture recommendations

**How to run:**
```bash
jupyter notebook src/ai_integration_guide.ipynb

# OR view demo
open slides/ai_integration_demo.html
```

---

## 🎨 Standalone HTML Demos (No Installation Required!)

The `slides/` folder contains **fully self-contained HTML demos** that run entirely in your browser without any Python installation:

### Quick Access Demos:

1. **Contract Analytics Dashboard** - `slides/contract_analytics_dashboard.html`
   - Interactive contract extraction demo
   - AI risk analysis
   - Smart recommendations

2. **AI Agent Demo** - `slides/ai_agent_demo.html`
   - Live chat demonstration
   - Real-time AI responses
   - Performance metrics

3. **Sales Email Generator** - `slides/sales_email_generator_demo.html`
   - Email composition with AI
   - Tone analysis
   - Quality scoring

4. **Live Demo** - `slides/live_demo.html`
   - Full presentation-ready demo
   - Animated interactions
   - Customer service scenario

**To run any HTML demo:**
```bash
# Option 1: Double-click the .html file in your file browser

# Option 2: Open from command line
open slides/contract_analytics_dashboard.html  # macOS
start slides/contract_analytics_dashboard.html  # Windows
xdg-open slides/contract_analytics_dashboard.html  # Linux

# Option 3: Drag and drop the file into your browser
```

---

## 🔧 Backend Services

### Contract Demo Server
```bash
python src/contract_demo_server.py
```
- **Endpoint:** http://localhost:8000
- **API:** POST `/api/extract-contract` - Extract fields from contract text
- **Health:** GET `/api/health` - Check server status

### Opportunity Intelligence Server
```bash
python src/opportunity_intelligence_server.py
```
- **Endpoint:** http://localhost:5001
- **APIs:**
  - POST `/api/analyze_opportunity` - Analyze deal health
  - POST `/api/recommend_action` - Get next best action
  - POST `/api/generate_email` - Generate follow-up email

### RAG API Server
```bash
cd src/rag_backend
python api_server.py
```
- **Endpoint:** http://localhost:5000
- **APIs:**
  - POST `/query` - Natural language queries
  - GET `/health` - Health check

---

## 📊 Data Generation

To generate fresh mock Salesforce data for testing:

```bash
cd src/rag_backend
python mock_data_generator.py
```

This creates:
- 100 mock accounts
- 500 mock opportunities
- 2000 mock activities
- AI insights and competitive intelligence

Output: `revenue_data.json`

---

## 🎯 Common Workflows

### Workflow 1: Run a Complete Demo Presentation
```bash
# 1. Open the main presentation
open salesforce_ai_presentation.html

# 2. Navigate through slides with arrow keys
# 3. Interactive demos launch automatically
```

### Workflow 2: Explore AI Revenue Intelligence
```bash
# 1. Launch Jupyter
jupyter notebook src/salesforce_ai_revenue_intelligence.ipynb

# 2. Run all cells (Cell → Run All)
# 3. Explore interactive visualizations
# 4. View the auto-generated slides
```

### Workflow 3: Test Contract Extraction
```bash
# 1. Start the server
python src/contract_demo_server.py

# 2. Open the HTML demo
open slides/contract_summarization_demo.html

# 3. Paste contract text and see real-time extraction
```

### Workflow 4: RAG System Demo
```bash
# 1. Generate data
cd src/rag_backend
python mock_data_generator.py

# 2. Start API server
python api_server.py

# 3. Test queries via notebook or API
jupyter notebook src/agent_assist_rag_salesforce.ipynb
```

---

## 🔑 Environment Variables

Some demos require API keys:

```bash
# OpenAI (for GPT-4/GPT-5 powered demos)
export OPENAI_API_KEY='sk-...'

# Optional: For production deployments
export FLASK_ENV='production'
export FLASK_DEBUG='0'
```

Create a `.env` file for persistent configuration:
```bash
OPENAI_API_KEY=sk-...
FLASK_ENV=development
```

---

## 🐛 Troubleshooting

### Issue: Jupyter kernel not found
```bash
python -m ipykernel install --user --name=salesforce
jupyter notebook
# Select Kernel → Change Kernel → salesforce
```

### Issue: ModuleNotFoundError
```bash
pip install -r requirements.txt
# If still failing, reinstall specific package:
pip install --upgrade <package-name>
```

### Issue: OpenAI API errors
```bash
# Verify API key is set
echo $OPENAI_API_KEY  # Should display your key

# Test with simple script
python test_openai.py
```

### Issue: Port already in use
```bash
# Find and kill process on port 5000
lsof -ti:5000 | xargs kill -9  # macOS/Linux
netstat -ano | findstr :5000   # Windows (then kill PID)
```

### Issue: ChromaDB errors
```bash
# Clear ChromaDB cache
rm -rf src/rag_backend/chroma_db

# Regenerate data
cd src/rag_backend
python mock_data_generator.py
```

---

## 📦 Dependencies Overview

| Package | Purpose | Used In |
|---------|---------|---------|
| `flask` | Web API servers | Contract, Opportunity, RAG servers |
| `openai` | GPT integration | Contract extraction, email generation |
| `chromadb` | Vector database | RAG system |
| `sentence-transformers` | Text embeddings | RAG semantic search |
| `pandas` | Data analysis | All notebooks |
| `plotly` | Interactive visualizations | Revenue intelligence |
| `faker` | Mock data generation | Data generators |
| `jupyter` | Interactive notebooks | All .ipynb files |

---

## 🎓 Learning Path

**For beginners:**
1. Start with standalone HTML demos (no setup required)
2. Open `salesforce_ai_demo.html` for overview
3. Explore `slides/` for individual feature demos

**For developers:**
1. Install dependencies and set up environment
2. Run `contract_summarization_executed.ipynb` (easiest to start)
3. Explore `src/salesforce_ai_revenue_intelligence.ipynb` (most comprehensive)
4. Experiment with RAG backend for advanced AI features

**For presenters:**
1. Use `salesforce_ai_presentation.html` as main deck
2. Have backend servers running for live demos
3. Keep browser tabs open for quick demo switching

---

## 💡 Best Practices

1. **Always activate the virtual environment** before running Python code
2. **Run notebooks top-to-bottom** for proper state management
3. **Check server logs** when debugging API issues
4. **Regenerate mock data** if results seem stale
5. **Use Chrome/Firefox** for best HTML demo experience

---

## 🔗 Quick Links

| Demo | Notebook | HTML Demo | Server |
|------|----------|-----------|--------|
| Revenue Intelligence | `src/salesforce_ai_revenue_intelligence.ipynb` | `slides/ai_revenue_intelligence_demo.html` | N/A |
| Contract Extraction | `contract_summarization_executed.ipynb` | `slides/contract_analytics_dashboard.html` | `contract_demo_server.py` |
| Opportunity Intelligence | `lead_opportunity_intelligence_executed.ipynb` | `slides/lead_opportunity_intelligence_demo.html` | `opportunity_intelligence_server.py` |
| RAG Agent Assist | `src/agent_assist_rag_salesforce.ipynb` | `slides/rag_agent_assist_demo.html` | `rag_backend/api_server.py` |
| Email Generator | `src/sales_email_generator.ipynb` | `slides/sales_email_generator_demo.html` | N/A |

---

## 📞 Need Help?

- Check the **Troubleshooting** section above
- Review notebook comments for detailed explanations
- Examine `test_openai.py` for API connectivity testing
- Look at server console output for error messages

---

## 🎉 Quick Demo Commands

```bash
# One-liner to start everything
source .venv/bin/activate && \
python src/contract_demo_server.py & \
python src/opportunity_intelligence_server.py & \
jupyter notebook

# Open main presentation
open salesforce_ai_presentation.html

# View all available demos
open slides/
```

Happy demoing! 🚀
