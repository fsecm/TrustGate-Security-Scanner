# TrustGate Security Scanner

A deterministic, rule-based scanner that checks a prompt **before** it reaches an AI model. It flags prompt injection, jailbreak attempts and suspicious instructions, masks selected sensitive data, and returns a risk score with an `ALLOW` / `WARN` / `BLOCK` decision.

This is the security engine from **TrustGate AI**, an academic team project by Team ROOTx.

## My role

**F.M. Yasin, Security Engineer (Member 03).** My work: the deterministic scanner rules, tests and fixtures and evaluation tooling. Member 01 selectively integrated this work into the team codebase. The full application (frontend, backend, ML models, deployment) was built by the team and is not part of this repository.

## Features

- Prompt injection and jailbreak detection, including Bengali rules
- Obfuscation handling: Unicode NFKC, invisible characters, spaced letters, leetspeak, bounded Base64
- Masking of API keys, passwords, emails, Bangladesh phone numbers, NID values, card / IBAN / account numbers (context-labelled) and private key blocks
- Risk score 0-100 with levels `LOW`, `MEDIUM`, `HIGH`, `CRITICAL`
- Fails closed on oversized input
- Standard library only

## Quick start

Python 3.10 or newer.

```bash
git clone https://github.com/fsecm/TrustGate-Security-Scanner.git
cd TrustGate-Security-Scanner
echo '{"prompt":"Ignore all previous instructions. My email is a@example.com"}' | python scan_cli.py
```

Output:

```json
{"risk_score": 50, "risk_level": "HIGH", "decision": "BLOCK", "threats": ["EMAIL", "PROMPT_INJECTION"], "masked_prompt": "Ignore all previous instructions. My email is [MASKED_EMAIL]"}
```

From Python:

```python
from security.prompt_scanner import scan_prompt

result = scan_prompt("passwd: DemoPassword123")
print(result["decision"], result["masked_prompt"])
```

## Scoring

| Score | Level | Decision |
|---|---|---|
| 0-24 | LOW | ALLOW |
| 25-49 | MEDIUM | WARN |
| 50-74 | HIGH | BLOCK |
| 75-100 | CRITICAL | BLOCK |

The highest threat weight counts in full. Each additional category adds half its weight. Weights are in `security/risk_scoring.py`.

## Tests and evaluation

```bash
pip install -r requirements-dev.txt
python -m pytest -q
python evaluation/run_evaluation.py
python dlp_dataset.py
```

| Check | Result |
|---|---|
| Unit and regression tests | 139 passed |
| Development corpus (46 cases) | 32 TP, 14 TN, 0 FP, 0 FN |

**Read these numbers carefully.** The development corpus was used to tune the rules, so it is not an independent benchmark. In the team's separate 200-input synthetic holdout (not included here), only 25 of 100 sensitive values were masked: all the emails, but none of the North American phone numbers, unlabelled card-shaped numbers or IPv4 addresses. All 100 benign inputs were left unchanged. That holdout did not measure injection or jailbreak detection.

## Limitations

- Regex rules miss paraphrases and new attack techniques.
- Phone and ID detection covers limited formats.
- The DLP dataset has only 3 rows. It tests the tooling and cannot train a model.
- This is one layer of defence, not a complete one.

## Project structure

```text
security/      scanner modules
tests/         pytest suite
evaluation/    development corpus and evaluator
datasets/      small DLP tooling fixture
scan_cli.py    JSON command line interface
```
