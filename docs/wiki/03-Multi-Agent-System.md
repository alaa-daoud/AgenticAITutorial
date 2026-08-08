# 3. Build a Multi-Agent System

The single ReAct agent owns the entire task. A multi-agent system separates the
work into roles and coordinates them through a shared state graph.

## Architecture

Open `src/tutorielIAAgentique/mas.py`. Its `AgentState` is the workflow's shared
blackboard. It contains the original query, plan, research, analysis, critique,
final answer, iteration count, and message history.

![Basic workflow](https://raw.githubusercontent.com/maximemorge/tutorielIAAgentique/HEAD/graph.png)

The workflow uses five roles:

| Agent | Responsibility |
| --- | --- |
| Orchestrator | Decompose the question into research and analysis tasks |
| Researcher | Search for factual and verifiable information |
| Analyst | Turn the research into conclusions and identify uncertainty |
| Critic | Approve the result or request improvements |
| Synthesizer | Produce a clear final answer |

## Follow the graph

The normal path is:

```text
Orchestrator → Researcher → Analyst → Critic → Synthesizer → END
```

The edge after the Critic is conditional. `should_retry` routes back to the
Researcher unless the critique contains `APPROVED` or the workflow has reached
its iteration limit. The limit is essential because model-based approval is not
guaranteed to converge.

## Run the workflow

```bash
python src/tutorielIAAgentique/mas.py
```

The example asks about the economic and social effects of generative AI in
France by 2030. It prints intermediate debug blocks, prints the final answer,
and exports the graph to `graph.png`.

## Observe shared-state updates

Each node receives the entire state but returns only the fields it changes. For
example, the Researcher returns `research`, while the Critic returns `critique`
and increments `iteration`. LangGraph merges those updates into the shared
state.

When modifying the workflow:

- declare every shared field in `AgentState`;
- ensure each node returns keys that exist in that state;
- initialize fields required by the first node that reads them; and
- cap every conditional retry route.

## Experiment

Change `REQ` to a question from your domain. Then modify one agent prompt at a
time and compare the trace. Keeping roles narrow usually makes it easier to see
which stage introduced an unsupported claim or weak conclusion.

Next: [Add scoring and fact-checking](04-Quality-and-Fact-Checking).
