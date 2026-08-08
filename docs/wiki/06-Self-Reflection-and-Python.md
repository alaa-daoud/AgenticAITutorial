# 6. Add Self-Reflection and Python Execution

The final examples evaluate the synthesized answer and give the Researcher a
specialized coding loop for numerical work.

## Self-reflection

`src/tutorielIAAgentique/masWithMemoryAndSelfReflect.py` asks the model to score
its answer for completeness, precision, and clarity. The application parses the
JSON scores and calculates a mean.

If the mean is too low and the self-reflection retry budget remains, the graph
routes back to research. Otherwise, it accepts and stores the answer. A separate
retry counter prevents self-reflection from creating an endless cycle.

Run it with:

```bash
python src/tutorielIAAgentique/masWithMemoryAndSelfReflect.py
```

Self-scoring is a heuristic, not an objective measurement: the same model may
overlook its own errors. For important evaluations, combine it with deterministic
checks, independent evaluator models, test cases, or human review.

## Mini-ReAct Python coder

`src/tutorielIAAgentique/masWithPython.py` detects numerical hints in the plan or
question. When detected, it launches `mini_react_coder`, which alternates between
a short thought and Python code, executes the code, and returns the observation
for another step.

The computed output is stored in `code_results`. Both the Analyst and
Synthesizer receive a truncated version so they can use calculated values in the
answer.

Run it with:

```bash
python src/tutorielIAAgentique/masWithPython.py
```

The bundled question asks for the standard deviation and median of building
heights, making it possible to verify whether the workflow delegates arithmetic
to Python.

## Security warning

The Python execution in these examples is educational. A regex blocklist and
timeout do not provide strong isolation. Production systems should execute
untrusted code in a hardened sandbox with operating-system isolation, resource
limits, no secrets, a restricted filesystem, and network access disabled by
default.

## Bring the components together

The extended workflow now has four feedback mechanisms:

1. the Critic can retry research;
2. the FactChecker can qualify factual claims;
3. memory can provide relevant earlier context; and
4. self-reflection can reject a weak synthesized answer.

Each loop needs its own explicit stopping condition, and every additional model
call increases latency and cost. Measure whether a component improves outcomes
before enabling it in a production path.

Next: [Exercises and troubleshooting](07-Exercises-and-Troubleshooting).
