# K Shreenidhi

I build AI systems that have to prove their output works before anyone trusts it.\
3rd-year CSE at NIE Mysore (2024–2028), 9.23 CGPA.

## [autoremediate](https://github.com/K-Shreenidhi/autoremediate)
SRE agent that turns a ticket and logs into a patch, tests it in a no-network Docker sandbox, and waits for human approval.

```mermaid
flowchart LR
    A[Ticket + logs] --> B[Diagnose and patch]
    B --> C[Run tests in sandbox]
    C -->|fail| B
    C -->|pass| D{Human approval}
    D -->|approve| E[Publish branch]
```

**Hardest problem:** making sure the patch a human approves is the one that gets published. Approval is tied to a SHA-256 hash of the diff, and publishing is refused if the diff changes.\
**Stack:** Python, LangGraph, MCP, PostgreSQL, Docker

## [SentryRouter](https://github.com/K-Shreenidhi/SentryRouter)
LLM inference gateway with per-client rate limits, provider failover and request deduplication, tested with mock providers.

**Hardest problem:** two simultaneous requests could both spend the last rate-limit token. The check and decrement now run as one atomic Lua script inside Redis.\
**Stack:** Python, FastAPI, Redis, Docker

## [vit-cifar10](https://github.com/K-Shreenidhi/vit-cifar10)
Vision Transformer from scratch in PyTorch, with no pretrained weights or built-in attention. 83.54% test accuracy.

**Hardest problem:** 4×4 patches split image features at their borders. Overlapping the patches, with the token count unchanged, raised test accuracy from 81.93% to 83.54%.\
**Stack:** Python, PyTorch

## Also built
- [Reviewguard](https://github.com/K-Shreenidhi/Reviewguard): AI reviewer that scores each changed file in a GitHub pull request for risk.
- [Nvme-Power-Monitor](https://github.com/K-Shreenidhi/Nvme-Power-Monitor): ML pipeline that predicts NVMe drive failure from telemetry.

**Tech:** Python, JavaScript, PyTorch, scikit-learn, LangGraph, FastAPI, React, PostgreSQL, Redis, Docker\
**Open to AI/ML and software engineering internships in Bangalore:** [shreenidhi.kuntnal06@gmail.com](mailto:shreenidhi.kuntnal06@gmail.com)
