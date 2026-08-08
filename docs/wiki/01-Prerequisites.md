# 1. Prerequisites

Prepare the following before starting the tutorial.

## Requirements

- Python 3.11 or later
- Git
- An internet connection
- A Groq API key from [Groq Console](https://console.groq.com)

Some examples also download a Hugging Face embedding model on first use. Make
sure the machine has enough free disk space for the model cache.

## 1. Clone the repository

```bash
git clone https://github.com/maximemorge/tutorielIAAgentique.git
cd tutorielIAAgentique
```

If you are already working from a local copy, change into its root directory
instead.

## 2. Create and activate a virtual environment

On Linux or macOS:

```bash
python -m venv .venv
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

On Windows Command Prompt:

```bat
python -m venv .venv
.venv\Scripts\activate.bat
```

## 3. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install -e .
```

The editable installation makes the package under `src/` importable while you
work through and modify the examples.

## 4. Configure the Groq API key

Copy the example environment file:

```bash
cp .env.example .env
```

On Windows Command Prompt, use:

```bat
copy .env.example .env
```

Open `.env` and replace the placeholder with your key:

```dotenv
GROQ_API_KEY=your_groq_api_key
```

Do not commit `.env` or share your API key. The repository ignores `.env` by
default.

## 5. Verify the local setup

Check that Python can import the package and its dependencies:

```bash
python -c "from tutorielIAAgentique.tools import calculate; print(calculate('6 * 7'))"
```

The command should print `42`. It does not make a model API call.

You are now ready to continue with the
[ReAct agent chapter](02-ReAct-Agent).
