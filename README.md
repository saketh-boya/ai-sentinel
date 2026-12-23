# AI Sentinel

**Security infrastructure for the age of autonomous AI.**

## Overview

AI Sentinel is an open-source project under development
that aims to provide an independent security and governance
layer for AI agents and their external tool interactions.

The project focuses on deterministic authorization,
least-privilege access, runtime security enforcement
and adversarial security testing.

## Development Status

Early development. Not production-ready.

## Planned Capabilities

- Deterministic security policy engine
- Agent tool-call authorization
- MCP security gateway
- Prompt injection risk mitigation
- Human approval workflows
- Security audit logging
- AI red teaming
- Agent security governance

## Current Milestone

v0.1 - Deterministic Security Policy Engine

The initial milestone focuses on evaluating structured
agent tool requests and returning an independent
authorization decision.

## Technology Stack

- Python 3.12
- Pydantic
- Pytest
- Ruff
- Mypy
- Bandit

## Development Setup

Requires Python 3.12.

Create and activate an isolated Python environment.

Install development dependencies:

    python -m pip install -e ".[dev]"

## Documentation

- Product vision: docs/MASTER_PLAN.md
- Architecture decisions: docs/adr/
- Engineering instructions: CLAUDE.md

## Security Notice

AI Sentinel is currently an experimental project.

Do not rely on it to protect production systems or
sensitive information.

## Author

Saketh Venkatesh Boya
