# Agentic AI Tutorial

## Installation

```bash
git clone https://github.com/maximemorge/tutorielIAAgentique.git
cd tutorielIAAgentique
python -m venv .venv
source .venv/bin/activate  # Linux/macOS
# On Windows:
# .venv\Scripts\activate
pip install -r requirements.txt
pip install -e .
cp .env.example .env       # Then enter your API key
```

## Project structure

```
tutorielIAAgentique/
├── src/
│   └── tutorielIAAgentique/
│       ├── agent.py
│       └── ...
├── tests/
│   └── ...
├── .env.example
├── .gitignore
├── README.md
└── requirements.txt
```

## Documentation

To take part in the tutorial, follow the instructions in the local
[English tutorial guide](docs/wiki/README.md).

## Prerequisites

- Python 3.11 or later
- A Groq API key (available at [console.groq.com](https://console.groq.com))

Before the tutorial, prepare your machine by following the local
[prerequisites guide](docs/wiki/01-prerequisites.md).
