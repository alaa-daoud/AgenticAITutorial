# Agentic AI Tutorial Guide

This local guide is the English-language documentation for the tutorial. It
introduces the examples in the order in which they are intended to be explored.

## Before you begin

Complete the [prerequisites](01-prerequisites.md) before running an example. The
examples use hosted language models and some of them query external services, so
an internet connection and a Groq API key are required.

## Tutorial path

### 1. ReAct agent

Start with `src/tutorielIAAgentique/agent.py`. It implements a ReAct loop that:

1. sends the question and system prompt to the language model;
2. parses one `Thought` and one `Action` from the response;
3. runs the requested tool and returns its observation to the model; and
4. repeats until the model produces a final answer or reaches the step limit.

The tools available to the agent are defined in
`src/tutorielIAAgentique/tools.py`:

- `search_web` searches DuckDuckGo;
- `fetch_wikipedia` retrieves an English Wikipedia summary;
- `calculate` evaluates a restricted mathematical expression; and
- `execute_python` runs a Python snippet with basic security checks and a time
  limit.

Try the ReAct examples from the repository root:

```bash
python tests/test_react_NewYork.py
python tests/test_react_Tokyo.py
python tests/test_react_weather.py
```

These files are executable demonstrations rather than isolated unit tests and
may make live network and API calls.

### 2. Multi-agent system

Next, open `src/tutorielIAAgentique/mas.py`. Its LangGraph workflow shares state
between five specialized agents:

1. the **Orchestrator** decomposes the question;
2. the **Researcher** gathers facts;
3. the **Analyst** draws conclusions;
4. the **Critic** approves the work or requests another research pass; and
5. the **Synthesizer** produces the final response.

Run the example with:

```bash
python src/tutorielIAAgentique/mas.py
```

The generated `graph.png` visualizes this workflow.

### 3. Scoring and fact-checking

Explore two extensions to the basic workflow:

- `masScore.py` asks the critic for a numeric quality score and uses the score
  when deciding whether to retry.
- `masFactChecker.py` inserts a FactChecker between the Researcher and Analyst.
  It extracts important claims, searches for supporting evidence, and labels
  each claim before analysis.

Run them with:

```bash
python src/tutorielIAAgentique/masScore.py
python src/tutorielIAAgentique/masFactChecker.py
```

### 4. Memory and self-reflection

The later examples add persistent vector memory and answer evaluation:

- `masWithMemory.py` stores prior question-and-answer pairs in FAISS and
  retrieves relevant context for later questions.
- `masWithMemoryAndSelfReflect.py` evaluates a synthesized answer before
  accepting it.
- `masWithPython.py` adds a small ReAct coding loop for questions that require
  numerical computation.

Run them with:

```bash
python src/tutorielIAAgentique/masWithMemory.py
python src/tutorielIAAgentique/masWithMemoryAndSelfReflect.py
python src/tutorielIAAgentique/masWithPython.py
```

The first use of the memory examples may download the configured Hugging Face
embedding model. The memory exists only for the lifetime of the Python process;
the examples reuse it across the sequence of questions in that process.

## Suggested experiments

- Change the example question while keeping the agent roles unchanged.
- Add a tool to the `TOOLS` registry and document it in the ReAct system prompt.
- Adjust the critic threshold or maximum retry count and compare the results.
- Inspect the generated workflow images after adding or removing a graph edge.
- Replace the sample prompts with prompts suited to your own domain.

## Troubleshooting

- **Missing API key:** confirm that `.env` exists and contains
  `GROQ_API_KEY`.
- **Rate-limit errors:** wait before retrying, reduce prompt sizes, or use fewer
  successive example queries.
- **Search failures:** verify internet access; DuckDuckGo and Wikipedia calls
  depend on external services.
- **Embedding download failures:** verify access to Hugging Face and rerun the
  memory example after the model is cached.

Return to the [repository README](../../README.md).
