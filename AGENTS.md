# AGENTS.md

## Project
This project processes handwritten linear algebra notes.

Goal:
Convert handwritten algebra notes into structured knowledge.

## Pipeline

1 Split PDF into page images
2 Analyze each page with AI
3 Detect math structures:
- definition
- lemma
- theorem
- proof

4 Build section summaries
5 Generate global summary

## Rules

1 Do not break project structure
2 All AI outputs must be JSON
3 Each page must include summary
4 Each section must include logical_flow

## Coding rules

- Use Python
- Modular code structure
