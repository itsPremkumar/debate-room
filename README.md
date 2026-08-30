# debate-room

A multi-agent debate & consensus framework implementing a structured k-round
debate loop between Proposer, Critic, and Judge roles, with deterministic
mock-LLM testing infrastructure.

## Quick Start

```bash
# Install in development mode
pip install -e ".[dev]"

# Run a mock debate
debate mock "Should we adopt microservices?" -k 3 --json

# Run a real debate (placeholder LLM — plug in your model)
debate run "Should we adopt microservices?" -k 3

# Show framework info
debate info
```

## Architecture

```
debate-room/
├── src/debate_room/
│   ├── __init__.py       # Package exports
│   ├── base.py           # (re-exports from roles/base)
│   ├── roles/
│   │   ├── base.py       # BaseRole, Message, LLMResponse, RoleConfig
│   │   └── __init__.py   # Proposer, Critic, Judge + configs
│   ├── mock.py           # MockLLM, JudgeMockLLM, etc.
│   ├── debate.py         # Debate loop, DebateResult, ConsensusScore
│   └── cli.py            # Command-line interface
├── tests/                # 81 mocked-LLM pytest tests
└── pyproject.toml
```

### Roles

| Role      | Responsibility                                    |
|-----------|---------------------------------------------------|
| Proposer  | Presents and defends an initial position         |
| Critic    | Identifies weaknesses, logical flaws, gaps        |
| Judge     | Evaluates final debate state; issues verdict     |

### Debate Loop

```
Round 0:  Proposer → initial proposal
          Critic → critique

Round 1..k-1: Proposer → refine proposal
              Critic → deeper critique

Final:  Judge → consensus score (verdict + 0.0–1.0 score + explanation)
```

### Consensus Scoring

The judge returns a JSON object:
```json
{"verdict": "accept", "score": 0.85, "explanation": "Strong case with minor weaknesses addressed."}
```

## Testing

All tests use `MockLLM` for deterministic behavior:

```bash
# Run all tests
pytest

# With coverage
pytest --cov=debate_room --cov-report=term-missing
```

## Integration

To use with a real LLM, provide any callable that accepts a prompt string
and returns a string:

```python
from debate_room.roles import Proposer, Critic, Judge
from debate_room.debate import Debate

def my_llm(prompt: str) -> str:
    # Call your model API here
    return model_response

proposer = Proposer(llm=my_llm)
critic = Critic(llm=my_llm)
judge = Judge(llm=my_llm)

debate = Debate(topic="My topic", k_rounds=3, proposer=proposer, critic=critic, judge=judge)
result = debate.run()
print(result.consensus.verdict, result.consensus.score)
```

## License

MIT — see [LICENSE](LICENSE).
