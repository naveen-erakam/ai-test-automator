# AI Test Automator

A web-based tool that converts Excel test cases into production-ready automation scripts
for Robot Framework or Playwright — with one click.

## The Workflow

```
Excel Test Cases → Upload → Choose Framework → Generate → Download ZIP
```

Each test case becomes its own separate file, all bundled in a ZIP.

## Tech Stack

- **Streamlit** (web UI — runs locally)
- **Groq API** (free — llama-3.3-70b)
- **openpyxl** (Excel reading)
- **Python** 3.11+

## Getting Started

```bash
pip install -r requirements.txt
cp .env.example .env
# Add your GROQ_API_KEY from console.groq.com

# Start the app
streamlit run webapp/streamlit_app.py
# Opens automatically at http://localhost:8501
```

## How to Use

1. Upload your Excel test cases file
2. Enter a feature name
3. Choose Robot Framework or Playwright
4. Click Generate Automation Scripts
5. Download the ZIP — each test case is a separate file

## ZIP Contents (example)

```
login_robot_20260525.zip
├── login_shared_settings.robot   ← shared Settings + Variables
├── TC001_valid_login.robot
├── TC002_invalid_credentials.robot
└── TC003_empty_fields.robot
```

---
*Built and maintained by [Naveen Erakam](https://github.com/naveen-erakam)*
