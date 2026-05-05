# AGENTS.md

## Purpose
This repository defines a Power BI knowledge assistant built with Copilot Studio configuration files. There is no application source code or build pipeline in this workspace.

## Key files and folders
- `agent.mcs.yml` — main agent instructions and metadata.
- `settings.mcs.yml` — Copilot Studio agent settings and model configuration.
- `knowledge/` — knowledge cards loaded into the agent from SharePoint.
- `topics/` — conversation flow and fallback topic definitions.

## What an AI coding agent should know
- The project is a Copilot Studio agent configuration, not a traditional codebase.
- Most changes are in YAML configuration and content files, especially `topics/` and `knowledge/`.
- The assistant must answer using only the available knowledge cards, as the root instruction says “No utilices información externa ni conocimiento general.”
- The agent’s written instructions are Spanish, so editing or extending content should preserve Spanish tone and domain language.

## Recommended behavior
- Prefer minimal, precise changes to topic rules and prompt instructions.
- Do not invent new reports or external data sources.
- If a user request is not supported by loaded knowledge, use the provided fallback phrasing.
- Keep assistant responses business-oriented, concise, and report-focused.

## Useful files when editing the assistant
- `topics/` — contains triggers and response templates for greetings, search, escalation, and error handling.
- `knowledge/` — contains the report metadata cards used for search and answer generation.
- `agent.mcs.yml` — holds the high-level behavior instructions and model hint.
- `settings.mcs.yml` — holds authentication and generative action settings.
