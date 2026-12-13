# GitHub Project Field Guide

**English** · [简体中文](README.zh-CN.md) · [Cookbook](docs/cookbook.md) · [JSON index](projects.json)

![GitHub Project Field Guide: 28 projects across 7 categories](assets/fieldguide.svg)

**28 projects in 7 categories.** Find a tool for the job, try a small example, and know what to check before you rely on it. A bilingual catalog of CLI tools, testing frameworks, local AI, data tools, and more.

**New: [Cookbook](docs/cookbook.md)** has install steps, copy-paste commands, and six combined workflows for every project.

## Start with a task

| If you want to… | Start here |
| --- | --- |
| Trace an error through unfamiliar code | [Command line & Git](#cli): find the source with ripgrep, then review your changes in lazygit. |
| Test a fragile form | [Testing & performance](#testing): use Playwright for the happy path and MSW for timeouts. |
| Keep a recording on your own machine | [Local AI](#ai): try a one-minute transcription in whisper.cpp. |
| Query a folder of CSVs | [Data analysis](#data): use DuckDB without setting up a database server. |

**Browse:** [CLI & Git](#cli) · [Testing](#testing) · [Local AI](#ai) · [Data](#data) · [Self-hosting](#self-host) · [Learning](#learning) · [Diagrams](#docs)

<a name="cli"></a>

## Command line & Git

| Project | Try this first | Watch for |
| --- | --- | --- |
| [BurntSushi/ripgrep](https://github.com/BurntSushi/ripgrep) | Search for an error message to find the code that emits it. | Hidden and ignored files are skipped by default. |
| [sharkdp/fd](https://github.com/sharkdp/fd) | Find every test fixture by filename and extension. | It skips hidden and ignored paths unless you opt in. |
| [junegunn/fzf](https://github.com/junegunn/fzf) | Pipe a list of branches into a fuzzy picker. | Start with a pipe. Shell integration varies by platform. |
| [jesseduffield/lazygit](https://github.com/jesseduffield/lazygit) | Review a diff and stage individual hunks for separate commits. | Check your branch first. Rebase can rewrite shared history. |

<a name="testing"></a>

## Testing & performance

| Project | Try this first | Watch for |
| --- | --- | --- |
| [microsoft/playwright](https://github.com/microsoft/playwright) | Run a sign-in flow in Chromium, Firefox and WebKit. | CI needs the browser binaries and their system dependencies. |
| [mswjs/msw](https://github.com/mswjs/msw) | Simulate a slow API and a failed request to test loading and retry states. | Keep a test against the real API. Mocks can drift. |
| [grafana/k6](https://github.com/grafana/k6) | Set latency and error-rate thresholds for a staging API under load. | Test only systems you own or have permission to test. |
| [sharkdp/hyperfine](https://github.com/sharkdp/hyperfine) | Benchmark two versions of a build command over repeated runs. | Keep inputs and machine load constant. Compare warm and cold caches separately. |

<a name="ai"></a>

## Local AI & document extraction

| Project | Try this first | Watch for |
| --- | --- | --- |
| [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) | Run a small GGUF model locally before comparing larger ones. | Check each model’s license and memory requirements. |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | Transcribe one minute locally. For Chinese, choose a multilingual model. | Replay key passages, especially when voices overlap. |
| [docling-project/docling](https://github.com/docling-project/docling) | Extract a two-column PDF and check the reading order. | Spot-check scanned pages and complex tables against the original. |
| [simonw/llm](https://github.com/simonw/llm) | Compare model outputs from the terminal with the same redacted sample. | Remote providers receive your input and may charge for requests. |

<a name="data"></a>

## Data analysis & publishing

| Project | Try this first | Watch for |
| --- | --- | --- |
| [duckdb/duckdb](https://github.com/duckdb/duckdb) | Query local CSV or Parquet files with SQL without running a server. | Designed for analytics, not a busy multi-user transaction service. |
| [jqlang/jq](https://github.com/jqlang/jq) | Turn a nested JSON response into a list of IDs and names. | Try a small sample first. Quoting differs across shells. |
| [marimo-team/marimo](https://github.com/marimo-team/marimo) | Turn a Python analysis into an interactive notebook you can review in Git. | Changing one input can rerun expensive downstream cells. |
| [simonw/datasette](https://github.com/simonw/datasette) | Turn a SQLite database into a browsable website and API. | Review tables, columns and permissions before sharing. |

<a name="self-host"></a>

## Self-hosting & sync

| Project | Try this first | Watch for |
| --- | --- | --- |
| [immich-app/immich](https://github.com/immich-app/immich) | Upload a test album from your phone and try timeline search. | Keep an independent backup of your originals. |
| [paperless-ngx/paperless-ngx](https://github.com/paperless-ngx/paperless-ngx) | Scan a few invoices and search for a supplier by name. | Verify OCR results and restrict access to sensitive records. |
| [louislam/uptime-kuma](https://github.com/louislam/uptime-kuma) | Monitor a service and trigger a test alert. | Use a separate host so one outage cannot silence both systems. |
| [syncthing/syncthing](https://github.com/syncthing/syncthing) | Sync a small test folder between two devices. | Deletions can sync too. Keep a separate backup. |

<a name="learning"></a>

## Hands-on learning

| Project | Try this first | Watch for |
| --- | --- | --- |
| [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) | Trace tensor shapes through an attention layer with a tiny input. | Full training takes far more time and compute than the examples. |
| [krahets/hello-algo](https://github.com/krahets/hello-algo) | Watch the binary search animation, then implement it from memory. | Test empty inputs, duplicates and missing values. |
| [jwasham/coding-interview-university](https://github.com/jwasham/coding-interview-university) | Build a one-week study plan around a gap in your interview prep. | Pick sections for your target role instead of completing every item. |
| [rust-lang/rustlings](https://github.com/rust-lang/rustlings) | Fix a short exercise on ownership, borrowing or error handling. | Install the Rust toolchain and use the Rust Book to unpack compiler errors. |

<a name="docs"></a>

## Documents & diagrams

| Project | Try this first | Watch for |
| --- | --- | --- |
| [jgm/pandoc](https://github.com/jgm/pandoc) | Convert one Markdown report to Word and HTML. | Check complex layouts by eye. PDF output may need a separate engine. |
| [excalidraw/excalidraw](https://github.com/excalidraw/excalidraw) | Sketch two interfaces and count the steps for the same task. | Save the editable drawing as well as the exported image. |
| [drawdb-io/drawdb](https://github.com/drawdb-io/drawdb) | Draw a database schema and export a first draft of the SQL. | Review the target dialect, indexes and constraints before running it. |
| [mermaid-js/mermaid](https://github.com/mermaid-js/mermaid) | Add a sequence diagram to a README and review it alongside the code. | Preview it where readers will see it. Renderer versions vary. |

## How picks are made

Entries need a clear first task, a distinct use case, and first-party documentation. This is not a ranking by stars. On December 13, 2026, all 28 upstream repositories were public, unarchived, and not forks. This guide links to projects without bundling, installing, or auditing them. Check upstream terms, dependencies, and permissions before deploying.

[Suggest a project or correction](CONTRIBUTING.md) · Looking for workflows for coding agents? See the [Agent Skills Field Guide](https://github.com/suzhiboy/agent-skills-fieldguide).
