# Cookbook: the first command for each of the 28 projects

**English** · [简体中文](cookbook.zh-CN.md) · [Back to catalog](../README.md)

Each entry gives **install, a copy-paste minimal example, and one common pitfall**. Upstream docs are authoritative and versions change, so confirm with `--help` or the project docs. Replace paths and file names with your own.

**Jump to:** [CLI & Git](#cli) · [Testing](#testing) · [Local AI](#ai) · [Data](#data) · [Self-hosting](#self-host) · [Learning](#learning) · [Docs & diagrams](#docs) · [Combined workflows](#workflows)

<a name="cli"></a>
## CLI & Git

### ripgrep
```bash
brew install ripgrep            # Debian/Ubuntu: apt install ripgrep; Windows: winget install BurntSushi.ripgrep.MSVC
rg "connection refused"                 # recursive, respects .gitignore
rg -n -C 3 "TimeoutError" src/          # line numbers + 3 lines of context
rg -t py "def main"                     # Python files only
rg --files -g "*.test.ts"               # list matching file names
rg -uu "API_KEY"                        # also search ignored and hidden files
```
Pitfall: if a search finds nothing, suspect ignore rules and retry with `-uu`.

### fd
```bash
brew install fd                 # Debian/Ubuntu package is fd-find, binary fdfind
fd -e md                        # all .md files
fd "test" -e ts --exclude node_modules
fd -H -I ".env"                 # include hidden and ignored files
fd -e log -x rm {}              # run a command per result (preview without -x first!)
```

### fzf
```bash
brew install fzf
git branch | fzf
git checkout "$(git branch --format='%(refname:short)' | fzf)"
rg --files | fzf --preview 'head -50 {}'
# Shell integration (Ctrl-R history, Ctrl-T files): add the eval/source line from the README
```

### lazygit
```bash
brew install lazygit && lazygit
```
Keys: `space` stages a file; open a file with `enter`, then `space` stages a single hunk; `c` commits; `P` pushes; `?` lists every key for the current panel. To split a large change: open the file, stage hunk by hunk, commit, repeat.

<a name="testing"></a>
## Testing & performance

### Playwright
```bash
npm init playwright@latest
npx playwright test
npx playwright test --ui
npx playwright codegen https://example.com     # record actions into test code
npx playwright show-report
```
```ts
import { test, expect } from '@playwright/test';
test('user sees the dashboard after login', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('Email').fill('demo@example.com');
  await page.getByLabel('Password').fill(process.env.DEMO_PASSWORD!);
  await page.getByRole('button', { name: 'Sign in' }).click();
  await expect(page.getByRole('heading', { name: 'Dashboard' })).toBeVisible();
});
```
Pitfall: in CI run `npx playwright install --with-deps`. Prefer role and label locators over CSS selectors.

### MSW
```bash
npm i -D msw
```
```ts
import { http, HttpResponse, delay } from 'msw';
import { setupServer } from 'msw/node';

export const server = setupServer(
  http.get('/api/orders', async () => { await delay(3000); return HttpResponse.json([]); }),   // slow
  http.post('/api/pay', () => HttpResponse.json({ error: 'card_declined' }, { status: 402 })), // failure
);
// test setup: beforeAll(() => server.listen()); afterEach(() => server.resetHandlers()); afterAll(() => server.close());
```
Use it to check loading states, retries, and error messages. It does not replace testing against the real API contract.

### k6
```bash
brew install k6
```
```js
// load.js
import http from 'k6/http';
import { check, sleep } from 'k6';
export const options = {
  vus: 20, duration: '30s',
  thresholds: { http_req_failed: ['rate<0.01'], http_req_duration: ['p(95)<500'] },
};
export default function () {
  const r = http.get('https://your-staging.example.com/health');
  check(r, { 'status 200': (x) => x.status === 200 });
  sleep(1);
}
```
Run `k6 run load.js`. A failed threshold gives a non-zero exit code, so it plugs straight into CI. Only test systems you own or are authorized to test.

### hyperfine
```bash
brew install hyperfine
hyperfine --warmup 3 'grep -r foo .' 'rg foo'
hyperfine --warmup 3 --export-markdown bench.md 'node old.js' 'node new.js'
hyperfine --prepare 'sync; echo 3 | sudo tee /proc/sys/vm/drop_caches' 'cmd'   # Linux cold cache
```

<a name="ai"></a>
## Local AI

### llama.cpp
```bash
brew install llama.cpp
llama-cli -hf ggml-org/gemma-3-1b-it-GGUF                    # downloads and chats
llama-server -hf ggml-org/gemma-3-1b-it-GGUF --port 8080     # OpenAI-compatible API
curl http://localhost:8080/v1/chat/completions -H 'Content-Type: application/json' \
  -d '{"messages":[{"role":"user","content":"Explain DNS in one sentence"}]}'
```
Start with a 1B–4B model to prove the pipeline, then scale up. Memory is roughly the model file size plus context overhead. Check each model's own license.

### whisper.cpp
```bash
git clone https://github.com/ggml-org/whisper.cpp && cd whisper.cpp
sh ./models/download-ggml-model.sh base          # use a multilingual model (no .en) for non-English audio
cmake -B build && cmake --build build -j --config Release
ffmpeg -i meeting.m4a -ar 16000 -ac 1 -c:a pcm_s16le meeting.wav
./build/bin/whisper-cli -m models/ggml-base.bin -f meeting.wav -l auto -osrt
```
Test on 60 seconds first (`ffmpeg ... -t 60`). `base` is fast but error-prone; use `small` or `medium` for important audio.

### Docling
```bash
pip install docling
docling paper.pdf --to md --output out/
```
```python
from docling.document_converter import DocumentConverter
doc = DocumentConverter().convert("paper.pdf").document
print(doc.export_to_markdown())
```
Spot-check table rows and columns, multi-column reading order, and headers or footers leaking into body text. The first run downloads models.

### llm (Simon Willison)
```bash
pipx install llm                        # or brew install llm
llm keys set openai
llm "Summarize the three anomalies in this log" < sample.log
llm -m gpt-4o-mini -s "You are a strict code reviewer" "Review this diff" < change.diff
llm install llm-ollama                  # local models
llm logs -n 3                           # every call is logged to local SQLite
```
Run the same redacted input through several models and compare before choosing one.

<a name="data"></a>
## Data

### DuckDB
```bash
brew install duckdb
duckdb -c "SELECT region, sum(amount) AS total FROM 'sales/*.csv' GROUP BY 1 ORDER BY 2 DESC LIMIT 10"
duckdb -c "COPY (SELECT * FROM 'big.csv') TO 'big.parquet' (FORMAT parquet)"
duckdb -c "DESCRIBE SELECT * FROM 'data.parquet'"
```

### jq
```bash
brew install jq
curl -s https://api.github.com/repos/jqlang/jq | jq '{name, stars: .stargazers_count, license: .license.spdx_id}'
jq -r '.items[] | [.id, .name] | @csv' data.json
jq 'map(select(.status == "failed")) | length' jobs.json
```
PowerShell quotes differently; put complex filters in a file and use `jq -f filter.jq`.

### marimo
```bash
pip install marimo
marimo edit analysis.py          # notebook is a plain .py file, diff-friendly
marimo run analysis.py           # serve as a read-only app
marimo convert old.ipynb -o new.py
```
Pitfall: cells form a dependency graph, so two cells cannot define the same variable.

### Datasette
```bash
pip install datasette
pip install sqlite-utils && sqlite-utils insert data.db sales sales.csv --csv
datasette data.db                                  # http://127.0.0.1:8001
datasette data.db --metadata metadata.yml          # titles, descriptions, permissions
```
Check every table and column before publishing. Do not expose private data on a public instance.

<a name="self-host"></a>
## Self-hosting

Rule: run on a test machine first and prove **backup and restore** before moving real data.

### Immich
```bash
mkdir immich && cd immich
# Download the latest docker-compose.yml and example .env from the official docs; set UPLOAD_LOCATION and the DB password
docker compose up -d
```
Back up both the upload location and the database. Read release notes before upgrading; the project moves fast and can ship breaking changes.

### Paperless-ngx
```bash
bash -c "$(curl --location --silent --show-error https://raw.githubusercontent.com/paperless-ngx/paperless-ngx/main/install-paperless-ngx.sh)"
```
Read the script before running it. Drop scans in the consume folder for automatic OCR; set OCR languages in config (for example `PAPERLESS_OCR_LANGUAGE=eng+deu`).

### Uptime Kuma
```bash
docker run -d --restart=always -p 3001:3001 -v uptime-kuma:/app/data --name uptime-kuma louislam/uptime-kuma:2
```
Open `http://localhost:3001`, create an admin, add an HTTP monitor and a notification channel. Run the monitor on a different machine than the services it watches.

### Syncthing
```bash
brew install syncthing && syncthing     # web UI at http://127.0.0.1:8384
```
Add each device's ID on the other, share one test folder, then delete a file and watch the deletion propagate. Turn on file versioning, and keep a real backup too.

<a name="learning"></a>
## Learning

- **LLMs-from-scratch**: `git clone https://github.com/rasbt/LLMs-from-scratch`, run the notebooks in chapter order, and print tensor shapes on tiny inputs first.
- **hello-algo**: read a section, close the page, re-implement it, and write three edge-case tests (empty, single element, duplicates).
- **coding-interview-university**: trim the list to your target role, set chapters per week, and tick off progress.
- **rustlings**: `cargo install rustlings && rustlings init && cd rustlings && rustlings`. Read the compiler error first, then the matching Book chapter.

<a name="docs"></a>
## Docs & diagrams

### Pandoc
```bash
brew install pandoc
pandoc report.md -o report.docx
pandoc report.md -o report.html --standalone --toc
pandoc report.md -o report.docx --reference-doc=template.docx   # apply house styles
pandoc report.md -o report.pdf --pdf-engine=xelatex             # PDF needs a LaTeX engine; CJK also needs -V CJKmainfont=...
```

### Excalidraw
Open [excalidraw.com](https://excalidraw.com), save the `.excalidraw` source and commit it. When exporting PNG, embed the scene so you can re-import and edit later.

### drawDB
Run online or locally. Design tables, export SQL for your target dialect, then review keys, indexes, and defaults.

### Mermaid
````markdown
```mermaid
sequenceDiagram
  User->>API: POST /login
  API->>DB: look up user
  DB-->>API: user record
  API-->>User: 200 + token
```
````
Preview locally: `npx -p @mermaid-js/mermaid-cli mmdc -i diagram.mmd -o diagram.svg`. GitHub renders it natively, though its version may lag newer syntax.

<a name="workflows"></a>
## Combined workflows

**1. Take over an unfamiliar repo (15 minutes)**
```bash
rg --files | head -50
rg -n "TODO|FIXME" | head -30
rg -n "the error text" -C 3
lazygit
```

**2. Prove a slow command got faster**
`hyperfine --warmup 3 'old' 'new' --export-markdown bench.md`, then paste the table into your PR.

**3. Publish CSVs as a queryable site**
`duckdb` to clean and export, `sqlite-utils insert`, then `datasette` (confirm no private data).

**4. Meeting recording to notes, fully local**
`ffmpeg` to 16 kHz wav, `whisper-cli` for text, `llm "Extract decisions and action items" < transcript.txt` (use a local model to keep data on the machine).

**5. PDF report to editable document**
`docling file.pdf --to md`, spot-check tables, `pandoc out.md -o out.docx`.

**6. Pre-release smoke test**
Playwright on login and checkout, MSW for timeouts and 4xx/5xx, k6 for a 30-second threshold check on staging.
