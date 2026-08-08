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

To take part in the tutorial, follow the instructions on the
[project wiki](https://github.com/maximemorge/tutorielIAAgentique/wiki).

## Prerequisites

- Python 3.11 or later
- A Groq API key (available at [console.groq.com](https://console.groq.com))

Before the tutorial, you can prepare your machine by following the instructions
[here](https://github.com/maximemorge/tutorielIAAgentique/wiki/01Prerequisites).
