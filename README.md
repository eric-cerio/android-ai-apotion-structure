# Android AI Workflow

An opinionated Claude Code operating system for building a multi-module Android app with
Kotlin, Jetpack Compose, and Clean Architecture.

## Why
AI-assisted development is only as good as the guardrails around it. This repo encodes our
architecture, standards, and review gates as machine-readable context so that every generated
feature looks like it was written by our best engineer on their best day.

## Layout
| Folder              | Purpose                              |
| ------------------- | ------------------------------------ |
| `.claude/agents`    | Specialized AI personas              |
| `.claude/skills`    | Reusable generation capabilities     |
| `.claude/rules`     | Non-negotiable engineering standards |
| `.claude/workflows` | Multi-step automation pipelines      |
| `.claude/templates` | Scaffolding blueprints               |
| `.claude/context`   | Persistent project knowledge         |
| `.claude/commands`  | Slash-command style actions          |

## Quick start
1. Open this repo in Claude Code.
2. Run `/create-feature` and describe the feature.
3. The workflow drives architect → api → domain → ui → testing → review agents.
4. Review the diff against `.claude/rules/review-checklist.md` before merging.

## Two-project usage
This `.claude/` directory is designed to be portable. Drop it into either Android project; it
reads `company-context.md` (org-wide) and the project's own `context/` files so guidance stays
consistent across both codebases while respecting each project's conventions.
