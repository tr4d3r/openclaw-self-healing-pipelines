# OpenClaw Self-Healing Pipelines

Self-healing CI/CD pipelines via OpenClaw integration with GitLab Runners.

@./.taskmaster/CLAUDE.md

## Project Structure

```
├── .taskmaster/          # Task Master AI workspace
│   ├── tasks/            # Task definitions
│   ├── docs/             # AI working files, PRD
│   └── reports/          # Analysis reports
├── src/                  # Source code
├── tests/                # Test suite
└── .gitlab-ci.yml        # Pipeline configuration
```

## Tech Stack

- Python
- GitLab CI/CD
- OpenClaw (Claude Code agent framework)
- Docker-in-Docker for sandboxed execution
