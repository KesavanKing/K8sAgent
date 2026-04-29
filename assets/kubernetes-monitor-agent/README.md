# Kubernetes Monitor Agent

An AI agent that monitors Kubernetes cluster events, detects errors and failures, and autonomously attempts to resolve them.

## Overview

Uses A2A Protocol, LangGraph, LiteLLM, and Application Foundation SDK.

## Structure

- `app/main.py` - A2A server entry
- `app/agent_executor.py` - Request handling
- `app/agent.py` - Agent logic

## Local Development

Requires SAP Artifactory credentials. Use `sap-agent-run-local` skill for instructions.
