---
inclusion: auto
description: Azure DevOps work item integration, state workflows, DevOpsCli commands, and team/area-path reference for the Kotoba Genshi project.
---

# Azure DevOps Work Item Integration

## Connection

- Organization: `ajfct`
- Project: `Kotoba Genshi`
- PAT file: `DevOps.pat.json` (project root — never commit this)
- API Base: `https://dev.azure.com/ajfct/Kotoba%20Genshi`

## Work Item Hierarchy

```
Epic
  └── User Story (or Feature)
        └── Task
```

- **Epics**: Large initiatives tracked on the Kanban board
- **User Stories**: Deliverable units of work under an Epic (estimated, assigned)
- **Tasks**: To-do items under a User Story (< 8 hours, no estimate, inherit assignment from parent)

## State Workflows

### Epic States
Ideation → Estimating → Estimated → Approved By Business → Approved by IT → Backlog → Specifications / Designed → In Development → Local POC → Implemented in Cloud/DEV → Unit Tested in DEV → Code Review / PR Approved → Deployed to Test → Maintenance Mode

### User Story / Feature States
Backlog → Designed → Estimating → Estimated → In Development → Local POC → Implemented in DEV → Unit Tested in DEV → Deployed to Test → End User Tested in Test → Pushed to Prod

### Task States
New → Active → Closed

## Time Tracking

- **Start**: When item enters "In Development"
- **Stop**: When item enters "Pushed to Prod"
- Azure DevOps revision history records all state transitions with timestamps
- A custom report will compare Estimated vs Actual (time from In Development to Pushed to Prod)

## Estimation

- User Stories and Features have an "Estimate Unit" field (Hours or Story Points)
- Epic estimates = sum of child User Story/Feature estimates, or set directly
- Tasks have no estimate — their effort is included in the parent User Story estimate

## Assignment

- User Stories and Features are assigned after Spec/Design phase
- Tasks inherit assignment from their parent User Story/Feature
- Rule: "Assigned To" is required before moving to "In Development"

## How to Query Work Items

### Get all Epics with states
```
POST _apis/wit/wiql
Body: {"query": "SELECT [System.Id], [System.Title], [System.State] FROM workitems WHERE [System.WorkItemType] = 'Epic' ORDER BY [System.State]"}
```

### Get User Stories under an Epic
```
POST _apis/wit/wiql
Body: {"query": "SELECT [System.Id], [System.Title], [System.State] FROM workitems WHERE [System.WorkItemType] = 'User Story' AND [System.Parent] = {epicId}"}
```

### Get Tasks under a User Story
```
POST _apis/wit/wiql
Body: {"query": "SELECT [System.Id], [System.Title], [System.State] FROM workitems WHERE [System.WorkItemType] = 'Task' AND [System.Parent] = {storyId}"}
```

## Teams and Area Paths

| Team | Area Path | Focus |
|------|-----------|-------|
| Kotoba Genshi Team | (all) | Epic-level board |
| Applications | Kotoba Genshi\Applications | App epics |
| Kotoba Format | Kotoba Genshi\Kotoba Format | Binary format work |
| Infrastructure | Kotoba Genshi\Infrastructure | Terraform, DevOps |

## How to Create Work Items

Use the **DevOpsCli** tool for all Azure DevOps work item operations. Do NOT write raw PowerShell REST calls — use the compiled CLI instead.

### Prerequisites

- `DevOps.pat.json` must exist in the directory from which you run the CLI (typically the project root `d:\Source\GoogleAIStudio\UTX2\`)
- The CLI reads PAT, organization, and project from this file automatically

### Running the CLI

```
cd d:\Source\GoogleAIStudio\UTX2\DevOpsCli
dotnet run -- <command> <subcommand> [options]
```

### Create an Epic

```
cd d:\Source\GoogleAIStudio\UTX2\DevOpsCli
dotnet run -- create epic --title "Epic Title Here" --description "<div>HTML description</div>" --area-path "Kotoba Genshi\Infrastructure"
```

Options:
- `--title` (required) — Epic title
- `--description` (optional) — HTML-formatted description
- `--area-path` (optional) — defaults to "Kotoba Genshi"
- `--spec-file` (optional) — path to spec document to annotate with ADO ID
- `--spec-line` (optional) — line text to locate in the spec file for annotation

### Create a User Story (under an Epic)

```
cd d:\Source\GoogleAIStudio\UTX2\DevOpsCli
dotnet run -- create story --title "Story Title" --parent 840 --description "<div>Description</div>" --area-path "Kotoba Genshi\Applications"
```

Options:
- `--title` (required) — User Story title
- `--parent` (required) — parent Epic work item ID
- `--description` (optional) — HTML-formatted description
- `--area-path` (optional) — defaults to "Kotoba Genshi"
- `--spec-file` / `--spec-line` (optional) — spec annotation

### Create a Task (under a User Story)

```
cd d:\Source\GoogleAIStudio\UTX2\DevOpsCli
dotnet run -- create task --title "Task Title" --parent 1234 --area-path "Kotoba Genshi"
```

Options:
- `--title` (required) — Task title (1–255 characters)
- `--parent` (required) — parent User Story work item ID
- `--area-path` (optional) — defaults to "Kotoba Genshi"
- `--spec-file` / `--spec-line` (optional) — spec annotation

### Create Multiple Work Items (Batch)

```
cd d:\Source\GoogleAIStudio\UTX2\DevOpsCli
dotnet run -- create batch --file "path/to/batch.json"
```

Batch JSON format:
```json
{
  "items": [
    { "localRef": "story-1", "type": "User Story", "title": "Implement auth", "parentId": 840, "areaPath": "Kotoba Genshi\\Infrastructure" },
    { "localRef": "task-1", "type": "Task", "title": "Write PAT reader", "parentRef": "story-1" },
    { "localRef": "task-2", "type": "Task", "title": "Write tests", "parentRef": "story-1", "specFile": ".kiro/specs/feature/tasks.md", "specLine": "- Write tests" }
  ]
}
```

Items are created in dependency order (parents before children). `parentRef` references another item's `localRef` within the same batch. `parentId` references an existing ADO work item ID directly.

### Update a Work Item's State

```
cd d:\Source\GoogleAIStudio\UTX2\DevOpsCli
dotnet run -- update state --id 1234 --state "In Development"
```

Options:
- `--id` (required) — work item ID
- `--state` (required) — target state name (case-sensitive, see State Workflows above)

### Query Work Items

```
cd d:\Source\GoogleAIStudio\UTX2\DevOpsCli
dotnet run -- query --type "User Story" --parent 840 --state "Backlog"
```

Options:
- `--type` (required) — "Epic", "User Story", or "Task"
- `--parent` (optional) — filter by parent work item ID
- `--state` (optional) — filter by state

Output is a formatted table with ID, Title, and State columns.

### Spec File Annotation

When `--spec-file` and `--spec-line` are both provided on a create command, the CLI appends `[ADO #id]` to the matching line in the spec file after successful creation. This links spec documents to their ADO work items.

```
cd d:\Source\GoogleAIStudio\UTX2\DevOpsCli
dotnet run -- create epic --title "My Epic" --spec-file ".kiro/specs/my-feature/requirements.md" --spec-line "### Requirement 1: My Epic"
```

### Area Path Reference

| Team / Domain | Area Path |
|---------------|-----------|
| General / All | `Kotoba Genshi` |
| Applications | `Kotoba Genshi\Applications` |
| Kotoba Format | `Kotoba Genshi\Kotoba Format` |
| Infrastructure | `Kotoba Genshi\Infrastructure` |

Choose the Area Path that best matches the work item's domain. If omitted, defaults to `Kotoba Genshi`.

### Initial States (set automatically by the CLI)

| Type | Initial State |
|------|---------------|
| Epic | Ideation |
| User Story | Backlog |
| Task | New |

### Exit Codes

- `0` — success
- `1` — failure (error details written to stderr with unique error ID)

### Auto-Assignment

When a work item is moved to **"In Development"**, the CLI automatically sets `Assigned To` to `Alexander Flynn (alexanderjamesflynnct@gmail.com)`. This is required by the Azure DevOps workflow — items cannot enter "In Development" without an assignee.

### Error IDs

All errors include a unique ID for fast diagnosis:
- `ERR-DCLI-001` — PAT file not found
- `ERR-DCLI-002` — PAT file invalid JSON
- `ERR-DCLI-003` — PAT file missing required fields
- `ERR-DCLI-005` — Network timeout (30s)
- `ERR-DCLI-006` — HTTP error from Azure DevOps
- `ERR-DCLI-007` — Invalid state for work item type
- `ERR-DCLI-008` — Work item not found (404)
- `ERR-DCLI-010` — Title validation failed (empty or >255 chars)
- `ERR-DCLI-012` — Batch file not found or invalid
- `ERR-DCLI-013` — Batch dependency cycle detected

### Important Notes

- Always `cd` to the DevOpsCli project directory first: `cd d:\Source\GoogleAIStudio\UTX2\DevOpsCli`
- The PAT file (`DevOps.pat.json`) must be in the working directory from which `dotnet run` is invoked
- All output includes elapsed time in format `[+H:MM:SS]`
- Description field accepts HTML
- Always report back the created work item ID to the user

## Key Principle

Azure DevOps is the single source of truth for work items. Local `.kiro/specs/*/tasks.md` files are used during spec creation, then migrated to Azure DevOps. Once migrated, the local tasks.md is deleted and all task tracking happens in Azure DevOps.
