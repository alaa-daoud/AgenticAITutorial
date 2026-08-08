# 7. Exercises and Troubleshooting

## Exercises

### Beginner

1. Add a string-length tool to `tools.py`, register it, and update `prompt.md`.
2. Change the ReAct question and identify every Thought, Action, and Observation.
3. Change the multi-agent example question without changing the workflow.

### Intermediate

1. Make the critic score parser tolerate whitespace while rejecting values
   outside the expected range.
2. Include source URLs in the FactChecker report.
3. Replace character-based truncation with a token-aware strategy.
4. Add tests for `parse_action`, `strip_think`, and conditional routing.

### Advanced

1. Persist the FAISS index and reload it in a new process.
2. Add namespaces so one user's memory cannot be retrieved for another user.
3. Run the Researcher and Analyst subtasks in parallel and merge their outputs.
4. Evaluate several critic thresholds against a fixed question set and report
   quality, latency, and token usage.
5. Replace the educational Python runner with a hardened isolated sandbox.

## Troubleshooting

### `ModuleNotFoundError: tutorielIAAgentique`

Activate the virtual environment and install the project from the repository
root:

```bash
python -m pip install -e .
```

### Missing or invalid API key

Confirm that `.env` exists at the repository root and contains:

```dotenv
GROQ_API_KEY=your_groq_api_key
```

Do not wrap the value in placeholder brackets and do not commit the file.

### HTTP 429 or rate-limit errors

Wait before retrying, reduce the number of successive questions, shorten prompt
context, or use an account/model limit appropriate for the example. The
FactChecker makes several model calls per question and is more likely to reach a
limit.

### Search returns no results

Verify network access and retry with a shorter query. DuckDuckGo and Wikipedia
are external services, so their availability and result formats can change.

### Mermaid graph export fails

Graph rendering may require optional dependencies or network access depending
on the installed LangGraph version. The workflow can still execute even if PNG
export is unavailable; temporarily comment out the final
`draw_mermaid_png(...)` call while diagnosing rendering.

### Embedding model download fails

The memory examples download a Hugging Face model on first use. Confirm network
access and available disk space, then rerun after the model is cached.

### The agent repeats actions

Inspect the raw response and observation. Confirm that `prompt.md` lists the
tool with the same name used in `TOOLS`, and that the observation gives the model
new information. Keep `max_steps` bounded.

## Where to go next

- Replace example-only module execution with command-line entry points.
- Move prompts into versioned templates and test their output contracts.
- Add tracing and per-node token, latency, and cost metrics.
- Build an evaluation set before changing models or prompts.

Return to the [wiki home page](Home).
