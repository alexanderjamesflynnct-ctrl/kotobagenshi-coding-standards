# Coding Standards v2

> This is the authoritative version of the coding standards. Organized by domain for easier reference.

---

## Table of Contents

1. [C# Console Applications & Background Processes](#c-console-applications--background-processes)
2. [Multi-Threading Rules](#multi-threading-rules)
3. [Database & SQL](#database--sql)
4. [Logging & Error Handling](#logging--error-handling)
5. [Code Organization & File Structure](#code-organization--file-structure)
6. [Kotoba Format Standards](#kotoba-format-standards)
7. [Web UI Standards](#web-ui-standards)
8. [API Standards](#api-standards)
9. [Authentication & Security](#authentication--security)
10. [Timezone & Timestamps](#timezone--timestamps)
11. [Infrastructure & DevOps](#infrastructure--devops)
12. [CI/CD Pipelines](#cicd-pipelines)
13. [Source Control & Repos](#source-control--repos)
14. [Azure DevOps Work Items](#azure-devops-work-items)
15. [URL & Network Standards](#url--network-standards)
16. [Docker & Container Standards](#docker--container-standards)
17. [Testing](#testing)
18. [Documentation](#documentation)
19. [Configuration](#configuration)
20. [Resilience](#resilience)
21. [Developer Environment](#developer-environment)
22. [AI Assistant Workflow](#ai-assistant-workflow)
23. [AWS Cost Optimization](#aws-cost-optimization)

---

## C# Console Applications & Background Processes

1. **Never use the default `Program.cs` filename.** Name the main `.cs` file after the program/project (e.g., `NgramAnalyzer.cs`, `KotobaConverter.cs`).

2. **Always provide a `cd` to the project directory first** when giving instructions to run a program. Format:
   ```
   cd d:\Source\GoogleAIStudio\UTX2\ProjectName
   dotnet run -- <arguments>
   ```

3. **Long-running processes must report progress to the console periodically.** Write a progress line after each batch: current batch / total batches, percentage complete, elapsed time, ETA. Example: `Batch 142/1,100 (12.9%) | Elapsed: 4.2 min | ETA: 28.3 min | Rate: 34 batches/min`

4. **Console timestamps must show elapsed duration from program start.** Format: `[+00:00:04:32]` or `[+02:17:23:05]` (days:hours:minutes:seconds). All segments zero-padded to 2 digits. The elapsed timer starts from `Main()` entry.

5. **Long-running operations must emit a progress heartbeat every 60 seconds.** The heartbeat consists of two parts:
   - **Header line:** Printed once before the first heartbeat. Column names separated by `|`. Example:
     ```
     Total Encoded | +Since Last | Cache Entries | Last Title
     ```
   - **Data lines:** Printed every 60 seconds. Values aligned under the header columns, separated by `|`. Example:
     ```
              7,244 |         150 | 10,286,439 | The Adventures of Tom Sawyer
              7,431 |         187 | 10,395,715 | Moby Dick; or, The Whale
     ```
   Rules:
   - Include at least: a cumulative progress count, an incremental count since last heartbeat, and a context field (current item name, rate, or resource metric).
   - Values must be parseable — use consistent column widths and `|` separators so output can be grep'd or imported into a spreadsheet.
   - The heartbeat query must be lightweight and not block the main operation for more than 1-2 seconds.
   - Format elapsed time as `[+DD:HH:MM:SS]` at the start of each line.

6. **C# console apps processing large datasets must use 4 threads by default.** Use parallel processing via `SemaphoreSlim` or `Parallel.ForEachAsync` with a default concurrency of 4. Each thread gets its own database connection. Single-threaded only when items have sequential dependencies.

7. **Long-running processes should offer opt-in SNS text notifications.** Notifications sent at configurable intervals (default: every 10 completions). A final "COMPLETE" or "FAILED" notification is always sent.

8. **SNS topic naming: `kotobagenshi-{purpose}`.** Kebab-case. Example: `kotobagenshi-export-progress`.

9. **SNS notifications must not block the main process.** Wrap in try/catch. A failed notification must never crash the pipeline.

10. **Long-running processes must support clean restart without reprocessing.** When a console application processes a large dataset (books, articles, files), it must track which items have been successfully processed (e.g., via a status column in the database or a checkpoint file). On restart, the process must skip items already marked as completed and resume from where it left off. The resume mechanism must be automatic — no manual intervention or command-line flags required.

11. **Programs that process datasets must log total item counts at startup and completion.** When a program processes a corpus (books, articles, files, records), it must:
    - Log the total number of items in the source at the start of processing
    - Log the total number of items successfully processed at completion
    - Write these counts to a persistent location (S3 metadata file, database table, or summary JSON) — not just to the console log
    - Example: `{"source": "wikipedia-en", "totalArticles": 24860000, "encoded": 24860000, "errors": 142, "timestamp": "2026-07-20T05:00:00Z"}`

12. **S3 processing programs must write a completion manifest.** When a program finishes processing all items at an S3 prefix, it must write a summary JSON file to S3 (e.g., `heartbeat/{tool}-{lang}/summary.json`) containing: total items processed, total errors, start time, end time, elapsed duration, and any relevant metrics.

---

## Multi-Threading Rules

13. **Individual work items must not crash the batch.** Try/catch per item. Log warnings for failures and continue processing remaining items.

14. **Use unlimited or generous timeouts for I/O in parallel contexts.** Multiple threads competing for database or file I/O will slow each other down. Use `CommandTimeout = 0` (unlimited) or very high values.

15. **Each thread gets its own connection/resource.** Never share a single SQL connection, file handle, or non-thread-safe resource across parallel threads.

16. **Use thread-safe collections.** `ConcurrentDictionary`, `ConcurrentBag`, `Interlocked` operations — never raw `Dictionary` or `List` in parallel code.

17. **Report progress from parallel operations.** Use `Interlocked.Increment` for counters and periodic console output so the user knows work is happening.

---

## Database & SQL

18. **Always commit transactions BEFORE disposing/closing database handles.**

19. **All SQL tables must have a primary key. Keys must be INT or BIGINT.** No VARCHAR, GUID, or composite-string keys. Heap tables are never acceptable for permanent data.

20. **Never load the full Dictionary into memory.** Use LMDB or targeted SQL queries. Exception: 64GB+ RAM with explicit decision.

21. **SQL bulk operations must be batched to prevent OOM.** 10K rows maximum per batch. Each batch creates its own DataTable.

22. **Per-item error handling in batch operations.** Failed batches fall back to row-by-row. One bad row never fails the entire source.

23. **Keyset paging over OFFSET/FETCH for large tables.** Use `WHERE Id > @lastId ORDER BY Id` for tables with 1M+ rows.

---

## Logging & Error Handling

24. **All methods must have logging** with configurable log levels (Trace–Critical). Adjustable at runtime.

25. **Every error log must have a unique ID** — `ERR-KLOG-0042` format. Searchable without stack traces.

26. **Error logs must include calling parameters.** Example: `[ERR-DIV-001] Divide(numerator=2, denominator=0) — DivideByZeroException: Attempted to divide by zero.`

27. **Try/catch blocks around all risky code.** Never let exceptions bubble unhandled in production.

28. **Application logs go to S3 (KTAS-style encoding), not local files.** Local logging is fallback only. Flushed to S3 when connectivity restored.

29. **All EC2/ECS processing instances must send stdout/stderr to CloudWatch Logs.** Every compute instance that runs a data processing program must configure the CloudWatch Logs agent to ship all console output to a CloudWatch log group. This ensures crash diagnostics are retained after instance termination. Log group naming: `/kotobagenshi/{tool}/{language}-{instance}`. Retention: 30 days minimum. This data will be encoded to .klog format for permanent archival.

30. **All CloudWatch logs must be exported to S3.** CloudWatch log groups must have an export configuration that writes logs to an S3 bucket (`kotobagenshi-logs-{env}`). S3 prefix: `cloudwatch/{log-group-name}/{year}/{month}/{day}/`. Retention in CloudWatch: 30 days (hot). Retention in S3: indefinite (cold archival, encoded to .klog). Export frequency: daily batch via Lambda or EventBridge.

---

## Code Organization & File Structure

31. **C#: One class per file.** Named after the class.

32. **Target 200 lines or less per file.** C# classes and React components. Exceptions allowed when splitting increases boilerplate.

33. **React: Separate components and files.** Each component in its own file. Shared hooks/utilities/types too.

---

## Kotoba Format Standards

34. **Use source-specific file extensions:**

| Source Type | Encoded | Compressed |
|-------------|---------|------------|
| Books / text | `.kotoba` | `.kotobaZ` |
| Log files | `.klog` | `.klogZ` |
| Markdown | `.kmd` | `.kmdZ` |
| Wikipedia | `.kwiki` | `.kwikiZ` |
| JSON | `.kjson` | `.kjsonZ` |
| XML | `.kxml` | `.kxmlZ` |
| HTML | `.khtml` | `.khtmlZ` |
| CSV | `.kcsv` | `.kcsvZ` |

All formats use KTB\0 magic bytes and 64-byte header.

35. **Encoded log files must meet the S3 minimum object size (128 KB) before upload.** Combine small files until threshold met.

36. **Same block size rule applies to Glacier cold-tier compression.**

---

## Web UI Standards

37. **Web UI is React, client-side only.** Static files hosted on S3/CloudFront. No SSR.

38. **No hardcoded strings in web pages.** All strings from localization database.

39. **UI elements must accommodate variable-length translated text.** Auto-size for 2-3x longer translations.

40. **Each environment must have a visibly distinct color scheme.** DEV=blue, Test=orange, Prod=green.

41. **Support multiple selectable themes.** Standard + dark mode. Schedulable. Per-user in Settings.

42. **English is the default and mandatory language.**

43. **All string changes must be audited.** Date, who, why, previous/new value.

44. **Every user action in the UI must be logged.** Clicks, navigation, form submissions — all recorded with user ID and timestamp.

45. **Never use default browser dialogs.** Custom modals matching the design system.

---

## API Standards

46. **All C# APIs must use the full controller syntax.** `[ApiController]`, `ControllerBase`, explicit route attributes. No minimal API.

47. **API controllers organized by business function.** One domain = one controller.

48. **Every deployed artifact must embed a version identifier.** Format: `{BuildNumber}-{ShortCommitHash}`. APIs return `X-App-Version` header + `/health` endpoint.

---

## Authentication & Security

49. **The Portal is the single authentication entry point for all web apps.** Non-portal apps redirect to Portal (not Cognito directly). Tokens in memory only — no localStorage/sessionStorage/cookies.

50. **All code must be scanned for security vulnerabilities.** SAST, SCA/NuGet audit, secret detection. No critical/high vulnerabilities allowed to merge.

51. **No PII passes through unaltered.** Mask/redact before encoding. Credit cards, SSNs, emails, phones → `XXXX-XXXX-XXXX-XXXX`.

52. **No credentials in repos.** PAT files, connection strings, API keys must be in `.gitignore`.

---

## Timezone & Timestamps

53. **All internal timestamps stored in UTC.**

54. **All displayed timestamps rendered in user's configured timezone.**

---

## Infrastructure & DevOps

55. **All AWS resources created via Terraform.** No manual console clicks.

56. **Work session pattern for cost minimization.** `terraform apply` to start → `terraform destroy` to end. Compute is ephemeral.

57. **A cleanup program must run before `terraform destroy`.** Empties S3 buckets (with download prompt), clears DynamoDB, removes state.

58. **A seeding step may run after `terraform apply`.** Upload test data/config to new buckets.

59. **Do not use AWS App Runner.** Not available for accounts after April 2026. Use ECS Fargate + ALB.

60. **EC2/ECS processing instances must have a unique instance ID in their status file name.** When multiple instances process data from the same queue, each instance must include a unique identifier as part of its heartbeat/status file path in S3. Example: `heartbeat/wiki-encoder-en-3/status.json`.

61. **If it isn't documented and statused, it isn't running and didn't happen.** All long-duration processing programs must:
    - Write status to a persistent, externally-observable location (S3, database, or file) at regular intervals
    - Status must be readable without connecting to the instance (no SSH/SSM required to determine health)
    - Status must include: what the program is doing, how far along it is, when it last updated, and any errors encountered
    - If a status file stops updating for longer than 2× the heartbeat interval, the process should be assumed dead
    - Recovery must be automatable from status alone
    - Exclusion: small/quick console apps that complete in under 60 seconds

---

## CI/CD Pipelines

62. **All code lives in Azure DevOps Repos.**

63. **Azure DevOps Pipelines per environment.** Separate pipelines for DEV, Test, Prod.

64. **Every pipeline YAML file must have a version comment at the top.** `# Version: X.Y`

65. **Use pre-configured AWS service connections:** `aws-dev`, `aws-test`, `aws-prod`, `aws-management`.

66. **Never use nested `workingDirectory` paths.** Repo root IS the working directory for single-repo checkout.

67. **Validate pipeline YAML paths against actual repo structure before committing.**

68. **Never use `file:` dependencies in package.json for CI builds.** Use Vite aliases + TypeScript paths + multi-repo checkout.

69. **One pipeline per environment.** `{app}-dev.yml`, `{app}-test.yml`, `{app}-prod.yml`.

---

## Source Control & Repos

70. **One repo per tool/service.**

71. **Repository naming: `{WorkItemId}-{ToolName}`.** Example: `332-KaikkiImporter`.

72. **Link repos to work items** via REST API Hyperlink relation.

73. **Push code immediately after creation.** No empty repos.

---

## Azure DevOps Work Items

74. **Every spec tracked in Azure DevOps.** Epic → User Stories → Tasks. Max 10 tasks per story.

75. **Epic not done until pipelines exist and code flows DEV → Test → Prod.**

76. **Connection details in `DevOps.pat.json`.** Never hardcoded. Must be in `.gitignore`.

77. **Azure DevOps interaction through the REST API.** Use `Invoke-RestMethod`. No `az devops` CLI.

---

## URL & Network Standards

78. **All user-facing URLs must be branded.** `https://{env}.kotobagenshi.io/{app-path}`. No AWS infrastructure URLs exposed.

79. **All user-facing endpoints must be HTTPS.**

---

## Docker & Container Standards

80. **APIs hosted on ECS Fargate or Kubernetes.** No EC2 management.

81. **Auto-scaling with hard caps.** Maximum limits prevent DDoS cost spikes.

82. **Keep only current + N-1 Docker images.** Older images purged automatically.

---

## Testing

83. **Target 100% unit test coverage.** Separate test project. Runs in DEV/Test only.

---

## Documentation

84. **All code must have documentation:** Library purpose, code paths (flow charts), change traceability.

---

## Configuration

85. **Never hardcode values that could change.** Connection strings, paths, thresholds, corpus identifiers — all from settings.json or CLI args.

---

## Resilience

86. **Decompress .gz files before parsing.** Use `GZipStream`. Never read compressed data as text.

---

## Developer Environment

87. **AWS CLI is configured locally** with DEV environment access.

88. **PowerShell + JSON: always use file references.** When passing JSON to AWS CLI or any command from PowerShell, never inline JSON as a string argument — PowerShell's quote escaping mangles it. Instead:
    - Write the JSON to a temporary or project file
    - Reference it with `file://path/to/file.json` in the CLI call
    - For complex or reusable inputs, commit the JSON file to the project and reference it directly

---

## AI Assistant Workflow

89. **When asking questions, provide a reference ID.** (Q1, Q2, Q3...)

90. **Append commands to `Commands.ps1`** with brief explanations. Persistent runbook.

91. **Log all console runs to `Console/` folder.** Format: `{ToolName}_{YYYYMMDD}_{HHmmss}.log`. The log file must be created by the C# program itself at startup — not via `Tee-Object` or shell redirection. Use a shared `Log()` method that writes to `Console.WriteLine` and a `StreamWriter`. The log file path is: `d:\Source\GoogleAIStudio\UTX2\Console\{AssemblyName}_{yyyyMMdd}_{HHmmss}.log`.

---

## AWS Cost Optimization

92. **Always search and recommend cost-optimized approaches to AWS interaction.** Before implementing any large-scale AWS operation, estimate the costs and present them to the operator for approval. There must be no cost surprises.
    - **Request costs:** S3 PUT/COPY/POST/LIST = $0.005/1000 (Tier-1). S3 GET/SELECT = $0.0004/1000 (Tier-2). Batch operations to minimize request count.
    - **Storage costs:** S3 Standard = $0.023/GB/month. Glacier = $0.004/GB/month. Choose tier by access frequency.
    - **Compute costs:** Present hourly rate × estimated duration before launching instances.
    - **Data transfer:** Intra-region S3↔EC2 is free. Cross-region and internet egress cost $0.09/GB.
    - **Cost estimates are mandatory** for any operation expected to exceed $5. Format: `Estimated cost: {breakdown} = ${total}`.
    - **Prefer fewer, larger operations** over many small ones. Batch writes, bulk downloads, multipart uploads.
    - **Monitor with Cost Explorer** after large operations. Use AWS Cost Anomaly Detection alerts as a safety net.
