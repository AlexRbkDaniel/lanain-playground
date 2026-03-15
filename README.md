# lanain-playground
Langchain playground project — a sandbox for experimenting with LangChain and OpenAI.

## Project Structure

```
lanain-playground/
├── .env.example        # Environment variable template (copy to .env and fill in your values)
├── .gitignore          # Python / venv / .env ignore rules
├── LICENSE
├── README.md
└── requirements.txt    # Python dependencies
```

> **Note:** The `.env` file is intentionally excluded from version control (see `.gitignore`).  
> Use `.env.example` as a starting point.

## Getting Started

### 1. Create a virtual environment

```bash
python3 -m venv venv
```

### 2. Activate the virtual environment

**macOS / Linux:**
```bash
source venv/bin/activate
```

**Windows (Command Prompt):**
```cmd
venv\Scripts\activate.bat
```

**Windows (PowerShell):**
```powershell
venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

```bash
cp .env.example .env
```

Open `.env` and replace the placeholder values with your actual API keys.

### 5. Deactivate the virtual environment (when done)

```bash
deactivate
```
