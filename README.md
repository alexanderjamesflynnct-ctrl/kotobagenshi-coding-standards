# Kotoba Genshi — Coding Standards

Standards governing AI agent-assisted development for the Kotoba Genshi platform. These are loaded as steering files by AWS Kiro to ensure AI agents follow established patterns when writing code, managing infrastructure, and interacting with AWS services.

## Contents

- **coding-standards.md** — 92 rules covering C# development, multi-threading, logging, infrastructure, CI/CD, cost optimization, and more
- **azure-devops-workflow.md** — Azure DevOps work item integration, state workflows, and CLI commands
- **ecs-architecture.md** — ECS Fargate architecture for consolidated web services

## Purpose

These standards serve as automated governance for AI pair-programming sessions. When an AI agent writes code, creates infrastructure, or makes architectural decisions, these rules constrain its output to match the team's established patterns — ensuring consistency across dozens of tools and services without manual code review of every line.

## Key Principles

- Cost optimization is mandatory (standard #92)
- Every process must be observable and statused (standard #61)
- Infrastructure is ephemeral and Terraform-managed (standard #55-56)
- All code flows through Azure DevOps pipelines (standard #62-69)
- PowerShell + JSON always uses file references (standard #88)
