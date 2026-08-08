# Agentic AI Tutorial

Welcome to the English GitHub Wiki for the Agentic AI tutorial. This course
starts with a single ReAct agent and progressively builds a multi-agent system
with quality control, fact-checking, memory, self-reflection, and code execution.

![Extended agent architecture](https://raw.githubusercontent.com/maximemorge/tutorielIAAgentique/HEAD/architectureEtendue.png)

## Course outline

Work through the chapters in order:

1. [Prerequisites](01-Prerequisites)
2. [Build a ReAct agent](02-ReAct-Agent)
3. [Build a multi-agent system](03-Multi-Agent-System)
4. [Add scoring and fact-checking](04-Quality-and-Fact-Checking)
5. [Add vector memory](05-Vector-Memory)
6. [Add self-reflection and Python execution](06-Self-Reflection-and-Python)
7. [Exercises and troubleshooting](07-Exercises-and-Troubleshooting)

The source version of every page lives in `docs/wiki/`. A GitHub Actions
workflow publishes those files to this repository's GitHub Wiki whenever the
documentation is changed on the default branch.

## What you will build

At the end of the course, the workflow can:

- decompose a user request into research and analysis tasks;
- search the web and retrieve encyclopedic information;
- check factual claims against independent search results;
- critique and retry weak answers;
- remember relevant earlier interactions with vector search;
- evaluate its own final answer; and
- run bounded Python calculations when numerical work is required.

## Repository map

| File | Purpose |
| --- | --- |
| `agent.py` | Single-agent ReAct loop |
| `tools.py` | Search, Wikipedia, calculator, and Python tools |
| `prompt.md` | ReAct protocol and tool instructions |
| `mas.py` | Basic LangGraph multi-agent workflow |
| `masScore.py` | Critic with a numeric quality threshold |
| `masFactChecker.py` | Workflow with claim verification |
| `masWithMemory.py` | Workflow with FAISS vector memory |
| `masWithMemoryAndSelfReflect.py` | Memory plus answer evaluation |
| `masWithPython.py` | Self-reflection plus a Python coding loop |

Start with the [prerequisites](01-Prerequisites).
