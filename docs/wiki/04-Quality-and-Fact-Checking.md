# 4. Add Scoring and Fact-Checking

The base Critic returns a qualitative decision. This chapter explores two ways
to make quality control more explicit.

## Numeric critic scores

`src/tutorielIAAgentique/masScore.py` asks the Critic to return a line in the
form `SCORE: X` followed by feedback. The router extracts the score and accepts
an answer at the configured threshold. If parsing fails, the fallback requests
another research pass rather than silently accepting an unknown result.

Run it with:

```bash
python src/tutorielIAAgentique/masScore.py
```

Try changing the threshold and compare answer quality, latency, and API usage.
A higher threshold can improve answers but also causes more retries.

## Independent claim verification

`src/tutorielIAAgentique/masFactChecker.py` inserts a FactChecker between the
Researcher and Analyst:

```text
Researcher → FactChecker → Analyst
```

The FactChecker:

1. truncates the research report to control prompt size;
2. extracts three to five important factual claims;
3. removes blank lines, list markers, and residual reasoning tags;
4. performs an independent DuckDuckGo search for each claim;
5. asks the model to label the claim `CONFIRMED`, `UNCERTAIN`, or `REFUTED`; and
6. stores the report in `fact_check` for the Analyst and Critic.

![Fact-checking workflow](https://raw.githubusercontent.com/maximemorge/tutorielIAAgentique/HEAD/graphFactChecker.png)

Run it with:

```bash
python src/tutorielIAAgentique/masFactChecker.py
```

## Understand the limitations

This pattern improves traceability, but it does not guarantee truth. Search
snippets may be incomplete, sources can repeat the same error, and the model can
misread evidence. For higher-stakes systems, retain source URLs, prefer primary
sources, compare independent sources, and allow a human reviewer to inspect the
evidence and verdict.

The example also pauses between model calls and retries rate-limited requests.
Those safeguards reduce failures but increase total runtime.

Next: [Add vector memory](05-Vector-Memory).
