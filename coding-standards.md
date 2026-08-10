# Coding Standards v3

> Reorganized from v2 (active through July 14, 2026). All standards preserved, grouped by domain, sequentially numbered.

**Created:** July 14, 2026

---

## Table of Contents

1. [Data Processing Architecture (HIGHEST PRIORITY)](#data-processing-architecture-highest-priority)
2. [C# Console Applications & Progress Reporting](#c-console-applications--progress-reporting)
3. [Multi-Threading](#multi-threading)
4. [Database & SQL](#database--sql)
5. [Logging & Error Handling](#logging--error-handling)
6. [Code Organization & File Structure](#code-organization--file-structure)
7. [Kotoba Format Standards](#kotoba-format-standards)
8. [Web UI Standards](#web-ui-standards)
9. [API Standards](#api-standards)
10. [Authentication & Security](#authentication--security)
11. [Timezone & Timestamps](#timezone--timestamps)
12. [Infrastructure & AWS](#infrastructure--aws)
13. [CI/CD Pipelines](#cicd-pipelines)
14. [Source Control & Repos](#source-control--repos)
15. [Azure DevOps Work Items](#azure-devops-work-items)
16. [URL & Network Standards](#url--network-standards)
17. [Docker & Container Standards](#docker--container-standards)
18. [Testing](#testing)
19. [Documentation](#documentation)
20. [Configuration](#configuration)
21. [Resilience](#resilience)
22. [Developer Environment](#developer-environment)
23. [AI Assistant Workflow](#ai-assistant-workflow)
24. [Credential Handling](#credential-handling)

---

## Data Processing Architecture (HIGHEST PRIORITY)

1. **Big Bang processing is PROHIBITED. Always process and write data in increments.** This standard takes precedence over all other standards. Every data processing program must:
    - Process data in discrete, completable units (files, batches, chunks)
    - Write/persist results after each unit completes — NEVER accumulate everything in memory and write once at the end
    - If the program crashes at any point, all previously completed units must be preserved and recoverable
    - On restart, the program must detect what was already completed and resume from where it left off
    - "Big Bang" means: process everything → store in memory → write all at once at the end. This is NEVER acceptable for any operation that takes more than 60 seconds.
    - Rationale: Crashes, OOM, disk full, timeouts, and instance terminations happen constantly in cloud environments. A Big Bang design means 100% of progress is lost on any failure. Incremental design means only the in-flight unit is lost.
    - Example violation: Building an entire LMDB from 623 chunks, then uploading. If it crashes on chunk 622, all progress is lost.
    - Example compliance: Process each chunk, flush to LMDB, checkpoint progress. Upload LMDB incrementally or in phases. On restart, skip already-processed chunks.

2. **Do not sacrifice fidelity for speed.** Never skip a record, drop data, or return partial results to avoid handling an error condition. If a database insert fails due to a race condition, retry with the correct approach (re-SELECT after duplicate key violation). If a file can't be processed, don't skip it silently — fix the underlying issue. Cutting corners to maintain throughput always creates larger problems downstream that are harder to diagnose and more expensive to fix.

3. **Never load unbounded lists into memory. Process in bounded pages.** When iterating over collections of unknown or large size (S3 object listings, database result sets, file enumerations), NEVER load the entire collection into memory before processing. Instead:
    - List one page at a time (e.g., 1000 items per S3 ListObjectsV2 call)
    - Process that page (batch, encode, upload, whatever the work is)
    - Then request the next page using the continuation token
    - This bounds memory usage to O(page_size) regardless of total collection size
    - Example violation: `var allObjects = new List<S3Object>(); do { list... allObjects.AddRange(...) } while(token); // then process allObjects` — this loads 19M objects into RAM
    - Example compliance: `do { var page = list(1000); processBatch(page); } while(token);` — constant memory, processes as it goes
    - This applies to: S3 listings, SQL query results, file system scans, API paginated responses
    - Corollary: If you find yourself accumulating items into an in-memory collection just to count or sort them, you're doing it wrong. Use streaming/pagination instead.

4. **Monitor memory usage. Fail gracefully before OOM.** Long-running processes must periodically check their memory consumption (e.g., `GC.GetTotalMemory()` or `Process.WorkingSet64`). If memory usage exceeds 75% of available RAM, the process must:
    - Log a warning with current and max memory
    - Attempt to reduce (flush caches, trim collections, force GC)
    - If still above 85%, gracefully terminate with a clear error message rather than letting the OS kill it via OOM
    - On EC2: self-terminate the instance cleanly (upload logs first) rather than crashing silently
    - Not everything needs to be in memory. If a full S3 prefix listing is needed, write it to a local file and process from disk — never accumulate unbounded data in RAM.

5. **Never accumulate large output in memory for a single final write.** If a process generates output (files, records, indexes), flush to disk or S3 periodically — at minimum after each processing page/batch. A crash or OOM near the end must not lose all prior work. Write incrementally, verify at the end.

6. **Record outputs of each pipeline step. Use them as inputs for subsequent steps.** Every step that produces output must record what it produced (file counts, item counts, total sizes) to a persistent tracking document (JSON, database, or manifest file). Subsequent steps must reference these recorded values rather than re-scanning the source. Examples:
    - When splitting a Wikipedia dump into articles: record the total articles produced. The encoder uses this number for progress calculation — not a costly S3 listing.
    - When encoding a corpus: record total files encoded and output size. The batcher uses this count to calculate progress against the known total.
    - When batching: record batches created and articles per batch. The uploader knows how many batches to expect.
    - Never scan S3, list files, or query databases just to count items that a previous step already counted. That information was known at the time of creation — capture it then, reference it later.
    - This eliminates expensive LIST operations, prevents memory issues from loading unbounded data, and provides instant progress calculation from known totals.

7. **Only modify fields that need modification.** When patching data in existing files, change ONLY the specific bytes/fields that require updating. Never overwrite adjacent fields with derived or duplicate data. If a record has an "original source ID" field, it must retain the original value — do not replace it with the new assigned ID even if the new ID is also stored elsewhere in the same record.

8. **All metadata required for search/discovery must be captured at encode time.** When encoding source material, extract and store all discoverable metadata (title, author, date, language, source identifier) alongside the encoded content. Rebuilding metadata after encoding is expensive and error-prone because the mapping between original source IDs and assigned IDs becomes increasingly complex. The encoder is the single point where source context is known — capture everything there.

9. **Expected failures are design failures, not acceptable behavior.** Never write code that attempts operations known to fail (e.g., downloading from URLs that don't exist). If 404s are expected for some entries, those entries should be removed from the input list before execution. Use authoritative APIs to discover what exists, then only attempt what's confirmed available. "Skip on 404" is a fallback for unexpected failures, not a strategy.

10. **Source lists for acquisition must come from configuration files, not hardcoded arrays.** The CorpusAcquirer's language lists must be read from external files (e.g., `active_wikipedia.txt`, `active_wiktionary.txt`) at runtime — not embedded as string arrays in C# source code. This allows updating what to download without recompiling. The authoritative source for these lists is the Wikimedia SiteMatrix API (`https://meta.wikimedia.org/w/api.php?action=sitematrix`). A separate utility generates the config files from the API; the acquirer just reads them.

---

## C# Console Applications & Progress Reporting

11. **Never use the default `Program.cs` filename.** Name the main `.cs` file after the program/project (e.g., `NgramAnalyzer.cs`, `KotobaConverter.cs`).

12. **Always provide a `cd` to the project directory first** when giving instructions to run a program. Format:
    ```
    cd d:\Source\GoogleAIStudio\UTX2\ProjectName
    dotnet run -- <arguments>
    ```

13. **Long-running processes must report progress to the console periodically.** Write a progress line after each batch: current batch / total batches, percentage complete, elapsed time, ETA. Example: `Batch 142/1,100 (12.9%) | Elapsed: 4.2 min | ETA: 28.3 min | Rate: 34 batches/min`

14. **Console timestamps must show elapsed duration from program start.** Format: `[+00:00:04:32]` or `[+02:17:23:05]` (days:hours:minutes:seconds). All segments zero-padded to 2 digits. The elapsed timer starts from `Main()` entry.

15. **Long-running operations must emit a progress heartbeat every 30 seconds.** The heartbeat consists of two parts:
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

16. **All progress/heartbeat lines must identify what is being processed.** Every progress line must include an abbreviated name or identifier of the current item (source name, file name, corpus, etc.). The operator must never see a generic progress line without knowing what it refers to. Example:
    - Good: `[+00:07:00] [DE-Wiki] Download: 1698 MB / 3232 MB (52.5%)`
    - Bad: `[+00:07:00] Download progress: 1698 MB / 3232 MB (52.5%)`
    This applies to all long-running operations: downloads, encodings, uploads, splits, analysis passes.

17. **Re-print the heartbeat header every 20 lines.** For long-running processes that run for hours, the header scrolls off screen and the operator loses track of which column is which. After every 20 data lines, re-print the header line. This ensures the columns are always identifiable without scrolling back.

18. **C# console apps processing large datasets must use 4 threads by default.** Use parallel processing via `SemaphoreSlim` or `Parallel.ForEachAsync` with a default concurrency of 4. Each thread gets its own database connection. Single-threaded only when items have sequential dependencies.

19. **Long-running processes should offer opt-in SNS text notifications.** Notifications sent at configurable intervals (default: every 10 completions). A final "COMPLETE" or "FAILED" notification is always sent.

20. **SNS topic naming: `kotobagenshi-{purpose}`.** Kebab-case. Example: `kotobagenshi-export-progress`.

21. **SNS notifications must not block the main process.** Wrap in try/catch. A failed notification must never crash the pipeline.

22. **Long-running processes must support clean restart without reprocessing.** When a console application processes a large dataset (books, articles, files), it must track which items have been successfully processed (e.g., via a status column in the database or a checkpoint file). On restart, the process must skip items already marked as completed and resume from where it left off. The resume mechanism must be automatic — no manual intervention or command-line flags required.

23. **Programs that process datasets must log total item counts at startup and completion.** When a program processes a corpus (books, articles, files, records), it must:
    - Log the total number of items in the source at the start of processing
    - Log the total number of items successfully processed at completion
    - Write these counts to a persistent location (S3 metadata file, database table, or summary JSON) — not just to the console log
    - Example: `{"source": "wikipedia-en", "totalArticles": 24860000, "encoded": 24860000, "errors": 142, "timestamp": "2026-07-20T05:00:00Z"}`

24. **S3 processing programs must write a completion manifest.** When a program finishes processing all items at an S3 prefix, it must write a summary JSON file to S3 (e.g., `heartbeat/{tool}-{lang}/summary.json`) containing: total items processed, total errors, start time, end time, elapsed duration, and any relevant metrics.

---

## Multi-Threading

25. **Individual work items must not crash the batch.** Try/catch per item. Log warnings for failures and continue processing remaining items.

26. **Use unlimited or generous timeouts for I/O in parallel contexts.** Multiple threads competing for database or file I/O will slow each other down. Use `CommandTimeout = 0` (unlimited) or very high values.

27. **Each thread gets its own connection/resource.** Never share a single SQL connection, file handle, or non-thread-safe resource across parallel threads.

28. **Use thread-safe collections.** `ConcurrentDictionary`, `ConcurrentBag`, `Interlocked` operations — never raw `Dictionary` or `List` in parallel code.

29. **Report progress from parallel operations.** Use `Interlocked.Increment` for counters and periodic console output so the user knows work is happening.

---

## Database & SQL

30. **Always commit transactions BEFORE disposing/closing database handles.**

31. **All SQL tables must have a primary key. Keys must be INT or BIGINT.** No VARCHAR, GUID, or composite-string keys. Heap tables are never acceptable for permanent data.

32. **Never load the full Dictionary into memory.** Use LMDB or targeted SQL queries. Exception: 64GB+ RAM with explicit decision.

33. **SQL bulk operations must be batched to prevent OOM.** 10K rows maximum per batch. Each batch creates its own DataTable.

34. **Per-item error handling in batch operations.** Failed batches fall back to row-by-row. One bad row never fails the entire source.

35. **Keyset paging over OFFSET/FETCH for large tables.** Use `WHERE Id > @lastId ORDER BY Id` for tables with 1M+ rows.

---

## Logging & Error Handling

36. **All methods must have logging** with configurable log levels (Trace–Critical). Adjustable at runtime.

37. **Every error log must have a unique ID** — `ERR-KLOG-0042` format. Searchable without stack traces.

38. **Error logs must include calling parameters.** Example: `[ERR-DIV-001] Divide(numerator=2, denominator=0) — DivideByZeroException: Attempted to divide by zero.`

39. **Try/catch blocks around all risky code.** Never let exceptions bubble unhandled in production.

40. **Application logs go to S3 (KTAS-style encoding), not local files.** Local logging is fallback only. Flushed to S3 when connectivity restored.

41. **All EC2/ECS processing instances must send stdout/stderr to CloudWatch Logs.** Every compute instance that runs a data processing program must configure the CloudWatch Logs agent to ship all console output to a CloudWatch log group. This ensures crash diagnostics are retained after instance termination. Log group naming: `/kotobagenshi/{tool}/{language}-{instance}`. Retention: 30 days minimum. This data will be encoded to .klog format for permanent archival.

42. **All CloudWatch logs must be exported to S3.** CloudWatch log groups must have an export configuration that writes logs to an S3 bucket (`kotobagenshi-logs-{env}`). S3 prefix: `cloudwatch/{log-group-name}/{year}/{month}/{day}/`. Retention in CloudWatch: 30 days (hot). Retention in S3: indefinite (cold archival, encoded to .klog). Export frequency: daily batch via Lambda or EventBridge.

---

## Code Organization & File Structure

43. **C#: One class per file.** Named after the class.

44. **Target 200 lines or less per file.** C# classes and React components. Exceptions allowed when splitting increases boilerplate.

45. **React: Separate components and files.** Each component in its own file. Shared hooks/utilities/types too.

---

## Kotoba Format Standards

46. **Use source-specific file extensions:**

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

47. **Encoded log files must meet the S3 minimum object size (128 KB) before upload.** Combine small files until threshold met.

48. **Same block size rule applies to Glacier cold-tier compression.**

---

## Web UI Standards

49. **Web UI is React, client-side only.** Static files hosted on S3/CloudFront. No SSR.

50. **No hardcoded strings in web pages.** All strings from localization database.

51. **UI elements must accommodate variable-length translated text.** Auto-size for 2-3x longer translations.

52. **Each environment must have a visibly distinct color scheme.** DEV=blue, Test=orange, Prod=green.

53. **Support multiple selectable themes.** Standard + dark mode. Schedulable. Per-user in Settings.

54. **English is the default and mandatory language.**

55. **All string changes must be audited.** Date, who, why, previous/new value.

56. **Every user action in the UI must be logged.** Clicks, navigation, form submissions — all recorded with user ID and timestamp.

57. **Never use default browser dialogs.** Custom modals matching the design system.

---

## API Standards

58. **All C# APIs must use the full controller syntax.** `[ApiController]`, `ControllerBase`, explicit route attributes. No minimal API.

59. **API controllers organized by business function.** One domain = one controller.

60. **Every deployed artifact must embed a version identifier.** Format: `{BuildNumber}-{ShortCommitHash}`. APIs return `X-App-Version` header + `/health` endpoint.

---

## Authentication & Security

61. **The Portal is the single authentication entry point for all web apps.** Non-portal apps redirect to Portal (not Cognito directly). Tokens in memory only — no localStorage/sessionStorage/cookies.

62. **All code must be scanned for security vulnerabilities.** SAST, SCA/NuGet audit, secret detection. No critical/high vulnerabilities allowed to merge.

63. **No PII passes through unaltered.** Mask/redact before encoding. Credit cards, SSNs, emails, phones → `XXXX-XXXX-XXXX-XXXX`.

64. **No credentials in repos.** PAT files, connection strings, API keys must be in `.gitignore`.

---

## Timezone & Timestamps

65. **All internal timestamps stored in UTC.**

66. **All displayed timestamps rendered in user's configured timezone.**

---

## Infrastructure & AWS

67. **All AWS resources created via Terraform.** No manual console clicks.

68. **Work session pattern for cost minimization.** `terraform apply` to start → `terraform destroy` to end. Compute is ephemeral.

69. **A cleanup program must run before `terraform destroy`.** Empties S3 buckets (with download prompt), clears DynamoDB, removes state.

70. **A seeding step may run after `terraform apply`.** Upload test data/config to new buckets.

71. **Do not use AWS App Runner.** Not available for accounts after April 2026. Use ECS Fargate + ALB.

72. **EC2/ECS processing instances must have a unique instance ID in their status file name.** When multiple instances process data from the same queue, each instance must include a unique identifier as part of its heartbeat/status file path in S3. Example: `heartbeat/wiki-encoder-en-3/status.json`.

73. **If it isn't documented and statused, it isn't running and didn't happen.** All long-duration processing programs must:
    - Write status to a persistent, externally-observable location (S3, database, or file) at regular intervals
    - Status must be readable without connecting to the instance (no SSH/SSM required to determine health)
    - Status must include: what the program is doing, how far along it is, when it last updated, and any errors encountered
    - If a status file stops updating for longer than 2× the heartbeat interval, the process should be assumed dead
    - Recovery must be automatable from status alone
    - Exclusion: small/quick console apps that complete in under 60 seconds

74. **Never upload files larger than 5 GB from the home network to S3.** The home connection drops long-lived TCP connections after 2-3 hours. Files > 5 GB must be either: (a) split into <2 GB chunks locally, uploaded individually, reassembled on EC2 (`cat parts > original`), or (b) downloaded directly on EC2 from the source (e.g., Wikimedia dumps downloaded on EC2 at data center speeds, then immediately available in-region).

75. **EC2 instance configuration reference.** Use the following instance types by workload:

| Workload | Instance Type | Notes |
|----------|--------------|-------|
| Serial downloads / light I/O | `t3.medium` | 2 vCPU, 4 GB RAM. Cheapest for sequential tasks. |
| Multi-threaded encoding | `c6i.xlarge` | 4 vCPU, 8 GB RAM. CPU-bound work. $0.085/hr. |
| Memory-intensive (dictionary in RAM) | `r6i.2xlarge` | 8 vCPU, 64 GB RAM. For full dictionary + parallel encode. |
| Single-file processing (large disk) | `t3.medium` + large gp3 | Disk size varies by largest file expected. |

76. **Standard EC2 deployment pattern.** All EC2 tools follow this pattern:
    - Tool is published as self-contained linux-x64: `dotnet publish -c Release -r linux-x64 --self-contained -o publish`
    - Binary uploaded to S3: `s3://kotobagenshi-corpus-sequences/tools/{ToolName}/`
    - Terraform config in `Terraform/{tool-name}/` with: `main.tf`, `variables.tf`, `user_data.sh`
    - `user_data.sh`: downloads tool from S3, runs it, uploads log to S3, shuts down
    - Safety net: `shutdown -h +{MAX_RUNTIME + 5}` scheduled at boot (prevents runaway costs)
    - IAM role: S3 read/write on `kotobagenshi-corpus-sequences` bucket + SSM for debugging
    - Security group: outbound-only (no inbound SSH — use SSM Session Manager)
    - Terraform backend: `s3://kotobagenshi-tfstate-dev` + DynamoDB lock table `kotobagenshi-tflock-dev`

77. **Terraform launch commands.** Standard process to launch an EC2 tool:
    ```
    cd d:\Source\GoogleAIStudio\UTX2\Terraform\{tool-name}
    terraform init
    terraform apply -auto-approve
    # Monitor: aws s3 cp s3://kotobagenshi-corpus-sequences/heartbeat/{tool-name}/status.json - --region us-east-1
    # After completion (instance self-terminates):
    terraform destroy -auto-approve
    ```

78. **S3 bucket and region.** All KotobaGenshi data lives in:
    - **Bucket:** `kotobagenshi-corpus-sequences`
    - **Region:** `us-east-1`
    - **Prefixes:**
      - `sources/` — raw source dumps (Wikipedia, LOC, etc.)
      - `betav1/` — encoded KWKB batch files
      - `kg/` — product files (catalog, index, titles, dictionary, frequency)
      - `tools/` — published EC2 tool binaries
      - `heartbeat/` — instance status/progress files
      - `logs/` — archived execution logs
      - `verification/` — corpus verification data

79. **Terraform state bucket is `kotobagenshi-tfstate-dev`** (NOT `kotobagenshi-terraform-state`). Lock table: `kotobagenshi-tflock-dev`. Every tool's backend config:
    ```hcl
    backend "s3" {
      bucket         = "kotobagenshi-tfstate-dev"
      key            = "{tool-name}/terraform.tfstate"
      region         = "us-east-1"
      dynamodb_table = "kotobagenshi-tflock-dev"
    }
    ```

80. **Heartbeat convention for EC2 tools.** Every EC2 tool writes a JSON status file to S3 periodically:
    - Key: `heartbeat/{tool-name}/status.json`
    - Content: `{ "status": "running|complete|failed", "progress": "...", "elapsed": "...", "lastUpdate": "..." }`
    - Final log uploaded to: `heartbeat/{tool-name}/final-log.txt`
    - Monitor from local: `aws s3 cp s3://kotobagenshi-corpus-sequences/heartbeat/{tool-name}/status.json - --region us-east-1 --no-verify-ssl`

81. **AWS CLI SSL workaround.** Local machine has an SSL cert issue with AWS CLI. Always use `--no-verify-ssl` flag for aws CLI commands from the local dev machine. This does NOT apply to EC2 instances (they have proper certs).

82. **All EC2 tools must be trackable by ToolStatus.** When creating a new EC2-based tool:
    - Tag the instance with `Name = kotobagenshi-{tool-name}` (Terraform `tags` block)
    - Add the tag name to `ToolTags` array in `ToolStatus/ToolStatus.cs`
    - Write the tool's log to `/var/log/{tool-name}.log` (via `exec > >(tee -a /var/log/{tool-name}.log)` in user_data.sh)
    - Add the log path to the SSM tail command chain in `ToolStatus.cs` (`GetLastLogLinesAsync`)
    - This ensures `dotnet run` in the ToolStatus project always shows all active EC2 jobs without manual configuration.
    - Run ToolStatus: `cd d:\Source\GoogleAIStudio\UTX2\ToolStatus && dotnet run`

83. **EC2 tools MUST use self-contained binaries. Never install .NET runtime on EC2.** Amazon Linux 2023 does not have .NET packages in its default repos. Installing via Microsoft's RPM feed is unreliable and adds startup latency. Instead:
    - Publish self-contained: `dotnet publish -c Release -r linux-x64 --self-contained`
    - Upload the single binary to S3: `aws s3 cp ./CorpusAcquirer s3://{bucket}/tools/{ToolName}/{ToolName}`
    - On EC2, just download + `chmod +x` + run
    - Set `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1` to avoid libicu dependency
    - This is the pattern used by CloudWikiEncoder, BatchConsolidator, and CloudSourceDownloader — all proven successful.

84. **Reuse the existing IAM instance profile `kotobagenshi-wiki-reassembly`.** Do NOT create new IAM roles per tool. This profile already has S3 read/write + SSM access. Reference it in Terraform as:
    ```hcl
    data "aws_iam_instance_profile" "wiki_reassembly" {
      name = "kotobagenshi-wiki-reassembly"
    }
    ```
    If a tool needs additional permissions (e.g., CloudWatch Logs), add an inline policy to the existing role.

85. **Set `instance_initiated_shutdown_behavior = "terminate"` on all EC2 tools.** Without this, `shutdown -h now` only stops the instance (keeps billing EBS). With this setting, shutdown = terminate = full cleanup.

86. **Minimal user_data.sh pattern for EC2 tools (copy this):**
    ```bash
    #!/bin/bash
    set -e
    BUCKET="{bucket}"
    WORK_DIR="/opt/{tool-name}"
    LOG="/var/log/{tool-name}.log"
    exec > >(tee -a "$LOG") 2>&1
    echo "[$(date -u +%H:%M:%S)] === {ToolName} Bootstrap ==="
    shutdown -h +{MAX_RUNTIME + 10} &
    mkdir -p "$WORK_DIR"
    aws s3 cp "s3://$BUCKET/tools/{ToolName}/{ToolName}" "$WORK_DIR/{ToolName}" --region us-east-1
    chmod +x "$WORK_DIR/{ToolName}"
    cd "$WORK_DIR"
    export DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1
    ./{ToolName} {args}
    EXIT_CODE=$?
    echo "[$(date -u +%H:%M:%S)] Exited with code: $EXIT_CODE"
    aws s3 cp "$LOG" "s3://$BUCKET/heartbeat/{tool-name}/final-log.txt" --region us-east-1
    shutdown -h now
    ```

87. **EC2 self-contained binaries MUST use `-p:PublishSingleFile=true`.** The `user_data.sh` pattern downloads a single executable from S3 (`aws s3 cp ... /ToolName`). If the publish produces 194 DLLs alongside the binary, the EC2 instance downloads only the executable and crashes with missing dependencies. Always publish as:
    ```bash
    dotnet publish -c Release -r linux-x64 --self-contained -p:PublishSingleFile=true -o ./publish
    ```
    This produces ONE file that bundles everything. Upload that single file to S3.

88. **All data-processing pipelines must launch EC2 and be trackable.** Every Azure DevOps pipeline that processes corpus data must follow this pattern:
    1. **Build:** `dotnet publish -c Release -r linux-x64 --self-contained -p:PublishSingleFile=true`
    2. **Upload binary to S3:** `aws s3 sync ./publish/ s3://{bucket}/tools/{ToolName}/ --delete`
    3. **Terraform Init + Apply:** Launch an EC2 instance using the established Terraform pattern
    4. **EC2 user_data.sh:** Downloads binary from S3, sets `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1`, runs it, uploads final log, then `shutdown -h now`
    5. **Heartbeat:** The tool writes periodic status to `s3://{bucket}/heartbeat/{tool-name}/status.json` so ToolStatus can track it
    6. **Self-terminate:** `instance_initiated_shutdown_behavior = "terminate"` ensures billing stops on completion

    The pipeline is a single trigger that does everything. No manual SSH, no separate "launch" step. The established reference implementation is `CorpusAcquirer/Terraform/` (main.tf, variables.tf, user_data.sh, pipeline YAML).

    Required elements in every processing pipeline Terraform:
    - State bucket: `kotobagenshi-tfstate-dev` with DynamoDB lock table `kotobagenshi-tflock-dev`
    - IAM profile: `kotobagenshi-wiki-reassembly` (reuse existing, has S3 + SSM)
    - Safety-net shutdown timer in user_data.sh
    - Final log upload to S3 before shutdown
    - `instance_initiated_shutdown_behavior = "terminate"`

89. **Always search and recommend cost-optimized approaches to AWS interaction.** Before implementing any large-scale AWS operation, estimate the costs and present them to the operator for approval. There must be no cost surprises.
    - **Request costs:** S3 PUT/COPY/POST/LIST = $0.005/1000 (Tier-1). S3 GET/SELECT = $0.0004/1000 (Tier-2). Batch operations to minimize request count.
    - **Storage costs:** S3 Standard = $0.023/GB/month. Glacier = $0.004/GB/month. Choose tier by access frequency.
    - **Compute costs:** Present hourly rate × estimated duration before launching instances.
    - **Data transfer:** Intra-region S3↔EC2 is free. Cross-region and internet egress cost $0.09/GB.
    - **Cost estimates are mandatory** for any operation expected to exceed $5. Format: `Estimated cost: {breakdown} = ${total}`.
    - **Prefer fewer, larger operations** over many small ones. Batch writes, bulk downloads, multipart uploads.
    - **Monitor with Cost Explorer** after large operations. Use AWS Cost Anomaly Detection alerts as a safety net.

### Lessons Learned (EC2 Deployment Failures)

These are documented failures that cost debugging time. Do not repeat them.

| # | Mistake | Symptom | Fix |
|---|---------|---------|-----|
| 1 | Tried `dnf install dotnet-runtime-10.0` | Instance crashes silently, no log in S3 | Use self-contained binary — NO runtime install |
| 2 | Created new IAM role per tool | Terraform conflicts with existing resources | Reuse `kotobagenshi-wiki-reassembly` profile |
| 3 | Wrong Terraform state bucket | State not found, apply creates duplicate resources | Use `kotobagenshi-tfstate-dev` + `kotobagenshi-tflock-dev` |
| 4 | Published 194-file output, user_data downloads single file | Binary runs but crashes on missing DLLs | Always `-p:PublishSingleFile=true` |
| 5 | Missing `instance_initiated_shutdown_behavior = "terminate"` | Instance stops but doesn't terminate, keeps billing | Always set to `"terminate"` |
| 6 | Missing `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1` | Binary crashes on missing libicu | Always set this env var before running |
| 7 | Uploading >5 GB from home | Connection drops after 2-3 hours, upload restarts from zero | Split into <2 GB chunks or download directly on EC2 |

---

## CI/CD Pipelines

90. **All code lives in Azure DevOps Repos.**

91. **Azure DevOps Pipelines per environment.** Separate pipelines for DEV, Test, Prod.

92. **Every pipeline YAML file must have a version comment at the top.** `# Version: X.Y`

93. **Use pre-configured AWS service connections:** `aws-dev`, `aws-test`, `aws-prod`, `aws-management`.

94. **Never use nested `workingDirectory` paths.** Repo root IS the working directory for single-repo checkout.

95. **Validate pipeline YAML paths against actual repo structure before committing.**

96. **Never use `file:` dependencies in package.json for CI builds.** Use Vite aliases + TypeScript paths + multi-repo checkout.

97. **One pipeline per environment.** `{app}-dev.yml`, `{app}-test.yml`, `{app}-prod.yml`.

98. **Never trigger pipelines programmatically without explicit user request.** The AI assistant may create pipelines, push code, and set up infrastructure — but pipeline execution (triggering a build/run) must be initiated by the human. The human wants to watch pipelines progress through steps in the Azure DevOps UI. Provide the pipeline name/ID and instructions for how to trigger it, but do not call the queue build API unless the user explicitly says "trigger it" or equivalent.

---

## Source Control & Repos

99. **One repo per tool/service.**

100. **Repository naming: `{WorkItemId}-{ToolName}`.** Example: `332-KaikkiImporter`.

101. **Link repos to work items** via REST API Hyperlink relation.

102. **Push code immediately after creation.** No empty repos.

---

## Azure DevOps Work Items

103. **Every spec tracked in Azure DevOps.** Epic → User Stories → Tasks. Max 10 tasks per story.

104. **Epic not done until pipelines exist and code flows DEV → Test → Prod.**

105. **Connection details in `DevOps.pat.json`.** Never hardcoded. Must be in `.gitignore`.

106. **Azure DevOps interaction through the REST API.** Use `Invoke-RestMethod`. No `az devops` CLI.

---

## URL & Network Standards

107. **All user-facing URLs must be branded.** `https://{env}.kotobagenshi.io/{app-path}`. No AWS infrastructure URLs exposed.

108. **All user-facing endpoints must be HTTPS.**

---

## Docker & Container Standards

109. **APIs hosted on ECS Fargate or Kubernetes.** No EC2 management.

110. **Auto-scaling with hard caps.** Maximum limits prevent DDoS cost spikes.

111. **Keep only current + N-1 Docker images.** Older images purged automatically.

---

## Testing

112. **Target 100% unit test coverage.** Separate test project. Runs in DEV/Test only.

---

## Documentation

113. **All code must have documentation:** Library purpose, code paths (flow charts), change traceability.

---

## Configuration

114. **Never hardcode values that could change.** Connection strings, paths, thresholds, corpus identifiers — all from settings.json or CLI args.

---

## Resilience

115. **Decompress .gz files before parsing.** Use `GZipStream`. Never read compressed data as text.

116. **Resilience over performance. Resilience over compression effectiveness.** When making architectural decisions about data storage, always choose the option that degrades gracefully over the option that is faster or smaller. A corrupt byte should destroy one article, not one batch. A corrupt sector should destroy one batch, not the entire card. Design every layer so that partial damage is survivable and the rest of the data remains accessible.

117. **Compress individually, not collectively.** Within batch files (KWKB), each article's body is compressed independently. The batch index and article headers remain uncompressed. This ensures:
    - A single bit flip only corrupts one article (not the whole batch)
    - The batch remains navigable even with corrupt articles (index + headers intact)
    - Individual articles can be decompressed on demand without touching other articles
    - The compression ratio penalty (~5-10% worse than full-batch compression) is acceptable for the resilience gain

118. **Headers and indexes must never be compressed.** Navigation structures (KWKB batch index, KTB article headers, Mulu catalog, Khoj token index) must remain uncompressed and directly seekable. Only content bodies are compressed. This ensures that even with storage degradation, the structure of the archive remains discoverable.

---

## Developer Environment

119. **AWS CLI is configured locally** with DEV environment access.

120. **PowerShell + JSON: always use file references.** When passing JSON to AWS CLI or any command from PowerShell, never inline JSON as a string argument — PowerShell's quote escaping mangles it. Instead:
    - Write the JSON to a temporary or project file
    - Reference it with `file://path/to/file.json` in the CLI call
    - For complex or reusable inputs, commit the JSON file to the project and reference it directly

---

## AI Assistant Workflow

121. **When asking questions, provide a reference ID.** (Q1, Q2, Q3...)

122. **Append commands to `Commands.ps1`** with brief explanations. Persistent runbook.

123. **Log all console runs to `Console/` folder.** Format: `{ToolName}_{YYYYMMDD}_{HHmmss}.log`. The log file must be created by the C# program itself at startup — not via `Tee-Object` or shell redirection. Use a shared `Log()` method that writes to `Console.WriteLine` and a `StreamWriter`. The log file path is: `d:\Source\GoogleAIStudio\UTX2\Console\{AssemblyName}_{yyyyMMdd}_{HHmmss}.log`.

---

## Credential Handling

124. **Never duplicate credentials across files.** PATs, API keys, connection strings, and secrets must exist in exactly ONE location (the designated credential file, e.g., `DevOps.pat.json`). Scripts that need credentials must READ from that single source file at runtime — never copy/paste credential values into script files. This minimizes the attack surface and ensures credential rotation only requires updating one file. Violations create multiple copies of secrets in version-controlled or workspace files that are difficult to track and revoke.
