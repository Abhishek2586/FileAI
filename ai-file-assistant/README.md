# AI-Based Smart File Assistant

An intelligent PDF question-answering system built with Flask, OpenAI, and ChromaDB for the Infosys internship project.

## 🎯 Project Overview

This application allows users to upload PDF documents and ask questions about their content using natural language. The system uses OpenAI's embeddings and GPT models to provide accurate, context-aware answers with source citations.

## ✨ Features

- **PDF Processing**: Extract and process text from multiple PDF documents
- **Semantic Search**: Find relevant information using vector similarity search
- **AI-Powered Q&A**: Get accurate answers to questions about your documents
- **Source Citations**: See exactly where answers come from
- **User-Friendly Interface**: Clean Streamlit UI for easy interaction

## 🛠️ Tech Stack

- **Frontend**: Custom UI (HTML/JS/CSS)
- **Backend**: Flask API
- **LLM**: OpenAI GPT-3.5-turbo / GPT-4
- **Embeddings**: OpenAI text-embedding-ada-002
- **Vector Database**: ChromaDB
- **PDF Processing**: PyMuPDF, pdfplumber
- **Language**: Python 3.10+

## 📋 Prerequisites

- Python 3.10 or higher
- OpenAI API key ([Get one here](https://platform.openai.com/))
- Git (optional, for version control)

## 🚀 Installation

### 1. Clone or Download the Project

```bash
git clone <your-repo-url>
cd ai-file-assistant
```

### 2. Create Virtual Environment

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**Mac/Linux:**
```bash
python -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Set Up Environment Variables

1. Copy `.env.example` to `.env`:
   ```bash
   copy .env.example .env  # Windows
   cp .env.example .env    # Mac/Linux
   ```

2. Edit `.env` and add your OpenAI API key:
   ```
   OPENAI_API_KEY=sk-your-actual-key-here
   ```

## 📁 Project Structure

```
ai-file-assistant/
├── modules/              # Core functionality modules
│   ├── pdf_processor.py      # PDF text extraction
│   ├── text_cleaner.py       # Text cleaning utilities
│   ├── text_chunker.py       # Text chunking logic
│   ├── openai_handler.py     # OpenAI API integration
│   └── embedding_pipeline.py # Embedding generation
├── tests/               # Test files
│   └── test_week1.py        # Week 1 integration tests
├── data/                # Data directory
│   └── test_data/           # Test PDFs (NIST documents)
├── docs/                # Documentation
├── api_server.py        # Main Flask API and File Server (Week 5+)
├── requirements.txt     # Python dependencies
├── .env.example         # Environment variables template
├── .gitignore          # Git ignore rules
└── README.md           # This file
```

## 🎮 Usage

### Testing Week 1 Modules

```bash
python tests/test_week1.py
```

### Running the Web App (Available from Week 5)

```bash
python api_server.py
```

## 📚 Development Roadmap

### ✅ Week 1: PDF Processing & Text Extraction
- PDF text extraction
- Text cleaning and preprocessing
- Text chunking with overlap
- OpenAI API integration
- Embedding generation

### 🔄 Week 2: OpenAI Integration & Embeddings
- Embedding pipeline optimization
- Comprehensive testing
- Bug fixes

### 📦 Week 3: Vector Database Setup
- ChromaDB integration
- Vector storage pipeline
- Data persistence

### 🔍 Week 4: Search & Q&A System
- Semantic search implementation
- Context building
- Q&A pipeline

### 🎨 Week 5-6: Web UI
- File upload interface
- Chat interface
- Document viewer
- Settings and analytics

### 🧪 Week 7: Testing & Optimization
- Unit tests
- Integration tests
- Performance optimization
- Security hardening

### 📝 Week 8: Documentation & Deployment
- Technical documentation
- User guide
- Deployment to Cloud Provider
- Final presentation

## 🧪 Testing with NIST PDFs

Place your NIST cybersecurity framework PDFs in `data/test_data/`:
- NIST_CSWP_29.pdf
- NIST_IR_8596_iprd.pdf
- NIST_SP_500-291r2.pdf
- IISF-Version-2.pdf

Sample questions to test:
- "What are the six functions of the NIST CSF?"
- "Explain the GOVERN function"
- "What is the difference between Tier 2 and Tier 3?"
- "How does the framework address supply chain risks?"

## 💰 Cost Estimate

- OpenAI API usage: ~$5-10 for the entire project
- Cloud hosting: Free tier available
- Total: Very affordable for a complete project

## 🐛 Troubleshooting

### Issue: OpenAI API errors
- Check your API key in `.env`
- Ensure you have credits in your OpenAI account
- Verify internet connection

### Issue: PDF processing fails
- Ensure PDFs are not corrupted
- Check file permissions
- Try with different PDF files

### Issue: Module import errors
- Ensure virtual environment is activated
- Run `pip install -r requirements.txt` again
- Check Python version (3.10+ required)

## 📄 License

This project is created for educational purposes as part of the Infosys internship program.

## 👤 Author

Created for Infosys Internship Project - AI-Based Smart File Assistant

## 🙏 Acknowledgments

- NIST for cybersecurity framework documentation
- OpenAI for GPT and embedding models
- Flask for the backend framework
- ChromaDB for vector database capabilities

---

**Status**: Week 1 Complete ✅
**Last Updated**: February 2026
