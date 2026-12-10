# Taskbean product brief

## Description

Taskbean is a local-first task manager for developers whose daily work includes coding agents, packaged as a GitHub Copilot plugin. Its CLI and Agent Skill let agents record work as they perform it. Its Dashboard canvas lets developers review, update, and report on tasks inside the GitHub Copilot app, and collect observe-only session evidence for review, without sending work data to a cloud service. The older desktop PWA is legacy and is not shipped, tested, or supported by the plugin.

## Primary audience

Developers who work locally across repositories with GitHub Copilot, Claude, or other coding agents and need a trustworthy record of completed, pending, blocked, and follow-up work.

## Jobs to be done

- Install the Taskbean CLI and Copilot plugin and connect them to local agent workflows.
- Record, update, block, complete, and report tasks from the CLI.
- Understand how Projects, Workspaces, Agent Sessions, and Tasks relate.
- Review agent-created work and supporting evidence in the Dashboard canvas.
- Reconcile missed work and produce report-ready summaries.
- Keep task and usage data on the local machine.

## Motivation

Agent-assisted development produces useful work across many sessions and worktrees, but transcripts are poor task records. Taskbean makes the work visible and accountable with concrete status, source attribution, dates, evidence, and report-ready language.

## Source

`taskbean/taskbean` is authoritative. Its `CONTEXT.md`, `PRODUCT.md`, implementation, and tests override this summary if they differ. Update this brief in the same pull request when the source audience, jobs, or positioning changes.
