# 2. Build a ReAct Agent

ReAct combines **reasoning** and **acting**. Instead of asking a model to answer
immediately, the application lets it choose a tool, observe the result, and
continue until it has enough evidence for a final answer.

## Understand the protocol

Open `src/tutorielIAAgentique/prompt.md`. The system prompt requires one of two
response shapes:

```text
Thought: a brief reason for the next step
Action: tool_name(arguments)
---END---
```

or:

```text
Final Answer: the completed answer
---END---
```

Restricting each turn to one action makes the loop predictable: the application
executes that action and supplies the resulting observation in the next turn.

## Inspect the tools

`src/tutorielIAAgentique/tools.py` exposes functions through the `TOOLS`
registry:

- `search_web(query)` returns three DuckDuckGo result snippets;
- `fetch_wikipedia(title)` returns up to 1,500 characters from an English
  Wikipedia summary;
- `calculate(expr)` evaluates a mathematical Python expression without normal
  built-ins; and
- `execute_python(code)` runs a bounded Python program after a blocklist check.

The Python sandbox is intentionally lightweight and is suitable for a tutorial,
not for executing untrusted production workloads.

## Follow the ReAct loop

Open `src/tutorielIAAgentique/agent.py` and follow `react_agent`:

1. It initializes the conversation with the system prompt and user question.
2. It invokes the Groq-hosted model.
3. If the reply contains `Final Answer:`, it returns the answer.
4. Otherwise, `parse_action` extracts the tool name and argument.
5. It invokes the matching function from `TOOLS`.
6. It appends the tool result as an `Observation` and starts the next step.
7. It stops after `max_steps` to prevent an endless loop.

## Run an example

After completing the prerequisites, run:

```bash
python tests/test_react_NewYork.py
```

The script asks for the average height of New York City's ten tallest
buildings. A successful trace normally searches for the heights and uses a
calculation before returning the answer.

Other demonstrations are available:

```bash
python tests/test_react_Tokyo.py
python tests/test_react_weather.py
python tests/test_tools.py
```

These are live demonstrations, so search results and model responses may vary.

## Add a tool

To extend the agent:

1. implement a function that accepts and returns strings;
2. add it to the `TOOLS` dictionary; and
3. document its exact name and arguments in `prompt.md`.

The prompt and registry must agree. Otherwise, the model may request a tool that
the application cannot dispatch.

Next: [Build a multi-agent system](03-Multi-Agent-System).
