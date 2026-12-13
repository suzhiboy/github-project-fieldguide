# 实战手册：28 个项目的第一条命令

[English](cookbook.md) · **简体中文** · [返回目录](../README.zh-CN.md)

每个项目给出：**安装 → 可直接复制的最小例子 → 一个常见坑**。命令以各项目官方文档为准，版本会变化，装好后用 `--help` 或官方文档核对。示例里的路径、文件名请替换成你自己的。

## 目录

[命令行与 Git](#cli) · [测试与性能](#testing) · [本地 AI](#ai) · [数据](#data) · [自托管](#self-host) · [学习](#learning) · [文档与图解](#docs) · [组合工作流](#workflows)

<a name="cli"></a>
## 命令行与 Git

### ripgrep
```bash
brew install ripgrep            # Debian/Ubuntu: apt install ripgrep；Windows: winget install BurntSushi.ripgrep.MSVC
rg "connection refused"                 # 递归搜索，自动跳过 .gitignore 中的文件
rg -n -C 3 "TimeoutError" src/          # 带行号和前后 3 行上下文
rg -t py "def main"                     # 只搜 Python 文件
rg --files -g "*.test.ts"               # 只列文件名
rg -uu "API_KEY"                        # 同时搜索被忽略和隐藏的文件
```
坑：搜不到时先怀疑被忽略规则过滤了，加 `-uu` 再试。

### fd
```bash
brew install fd                 # Debian/Ubuntu 包名为 fd-find，命令为 fdfind
fd -e md                        # 所有 .md 文件
fd "test" -e ts --exclude node_modules
fd -H -I ".env"                 # 包含隐藏和被忽略文件
fd -e log -x rm {}              # 对每个结果执行命令（先不带 -x 预览！）
```

### fzf
```bash
brew install fzf
git branch | fzf                                  # 模糊选择分支
git checkout "$(git branch --format='%(refname:short)' | fzf)"
rg --files | fzf --preview 'head -50 {}'          # 带预览选文件
# Shell 集成（Ctrl-R 搜历史、Ctrl-T 选文件）：按 README 添加 eval/source 那一行
```

### lazygit
```bash
brew install lazygit && lazygit
```
常用键：`space` 暂存文件，`enter` 进入文件后按 `space` 暂存单个 hunk，`c` 提交，`P` 推送，`?` 查看当前面板全部快捷键。想拆分一次大改动：进入文件、逐块暂存、提交，重复。

<a name="testing"></a>
## 测试与性能

### Playwright
```bash
npm init playwright@latest              # 向导会生成配置和示例测试
npx playwright test                     # 跑全部
npx playwright test --ui                # 可视化调试
npx playwright codegen https://example.com   # 录制操作，生成测试代码
npx playwright show-report
```
最小测试：
```ts
import { test, expect } from '@playwright/test';
test('登录后看到仪表盘', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('邮箱').fill('demo@example.com');
  await page.getByLabel('密码').fill(process.env.DEMO_PASSWORD!);
  await page.getByRole('button', { name: '登录' }).click();
  await expect(page.getByRole('heading', { name: '仪表盘' })).toBeVisible();
});
```
坑：CI 里用 `npx playwright install --with-deps` 装浏览器和系统依赖；优先用 role/label 定位，少用 CSS 选择器。

### MSW
```bash
npm i -D msw
```
```ts
import { http, HttpResponse, delay } from 'msw';
import { setupServer } from 'msw/node';

export const server = setupServer(
  http.get('/api/orders', async () => { await delay(3000); return HttpResponse.json([]); }),  // 慢接口
  http.post('/api/pay', () => HttpResponse.json({ error: 'card_declined' }, { status: 402 })), // 失败
);
// 测试 setup：beforeAll(() => server.listen()); afterEach(() => server.resetHandlers()); afterAll(() => server.close());
```
用途：验证加载态、重试、错误提示。别用它取代对真实接口契约的测试。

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
`k6 run load.js`；阈值不满足时退出码非 0，可直接接入 CI。只测自己的或获授权的环境。

### hyperfine
```bash
brew install hyperfine
hyperfine --warmup 3 'grep -r foo .' 'rg foo'
hyperfine --warmup 3 --export-markdown bench.md 'node old.js' 'node new.js'
hyperfine --prepare 'sync; echo 3 | sudo tee /proc/sys/vm/drop_caches' 'cmd'   # Linux：测冷缓存
```

<a name="ai"></a>
## 本地 AI

### llama.cpp
```bash
brew install llama.cpp
llama-cli -hf ggml-org/gemma-3-1b-it-GGUF           # 自动下载并交互对话
llama-server -hf ggml-org/gemma-3-1b-it-GGUF --port 8080   # 提供 OpenAI 兼容接口
curl http://localhost:8080/v1/chat/completions -H 'Content-Type: application/json' \
  -d '{"messages":[{"role":"user","content":"用一句话解释 DNS"}]}'
```
选型：先用 1B–4B 小模型跑通流程，再换大模型；内存约等于模型文件大小再加上下文开销。核对模型自己的许可。

### whisper.cpp
```bash
git clone https://github.com/ggml-org/whisper.cpp && cd whisper.cpp
sh ./models/download-ggml-model.sh base          # 中文用多语言模型（不带 .en）
cmake -B build && cmake --build build -j --config Release
ffmpeg -i meeting.m4a -ar 16000 -ac 1 -c:a pcm_s16le meeting.wav
./build/bin/whisper-cli -m models/ggml-base.bin -f meeting.wav -l zh -osrt
```
先截 60 秒试：`ffmpeg -i meeting.m4a -t 60 ...`。`base` 速度快但错字多，重要内容换 `small` 或 `medium`。

### Docling
```bash
pip install docling
docling paper.pdf --to md --output out/       # 输出 Markdown
```
```python
from docling.document_converter import DocumentConverter
doc = DocumentConverter().convert("paper.pdf").document
print(doc.export_to_markdown())
```
抽查：表格行列、多栏阅读顺序、页眉页脚是否混入正文。首次运行会下载模型。

### llm（Simon Willison）
```bash
pipx install llm                        # 或 brew install llm
llm keys set openai
llm "总结这段日志的三个异常" < sample.log
llm -m gpt-4o-mini -s "你是严格的代码审查员" "审查这个 diff" < change.diff
llm install llm-ollama                  # 接本地模型
llm logs -n 3                           # 所有调用都会记入本地 SQLite
```
同一脱敏输入跑多个模型，对比输出，再决定用哪个。

<a name="data"></a>
## 数据

### DuckDB
```bash
brew install duckdb
duckdb -c "SELECT region, sum(amount) AS total FROM 'sales/*.csv' GROUP BY 1 ORDER BY 2 DESC LIMIT 10"
duckdb -c "COPY (SELECT * FROM 'big.csv') TO 'big.parquet' (FORMAT parquet)"   # CSV 转 Parquet，后续查询更快
duckdb -c "DESCRIBE SELECT * FROM 'data.parquet'"
```

### jq
```bash
brew install jq
curl -s https://api.github.com/repos/jqlang/jq | jq '{name, stars: .stargazers_count, license: .license.spdx_id}'
jq -r '.items[] | [.id, .name] | @csv' data.json            # 转 CSV
jq 'map(select(.status == "failed")) | length' jobs.json     # 过滤并计数
```
Windows PowerShell 中引号规则不同，复杂过滤器写进文件用 `jq -f filter.jq`。

### marimo
```bash
pip install marimo
marimo edit analysis.py          # 新建/编辑笔记本，文件就是普通 .py，可 diff
marimo run analysis.py           # 作为只读应用运行
marimo convert old.ipynb -o new.py
```
坑：单元格之间是依赖图，不能在两个单元格里重复定义同一个变量。

### Datasette
```bash
pip install datasette
datasette data.db                                  # http://127.0.0.1:8001
pip install sqlite-utils && sqlite-utils insert data.db sales sales.csv --csv
datasette data.db --metadata metadata.yml          # 添加标题、说明与权限
```
发布前逐表检查字段；默认不要对公网开放含私有数据的实例。

<a name="self-host"></a>
## 自托管

通用原则：先在一台测试机跑，确认**备份和恢复**可用，再迁移真实数据。

### Immich
```bash
mkdir immich && cd immich
# 按官方文档下载最新 docker-compose.yml 与示例 .env，修改 UPLOAD_LOCATION 和数据库密码
docker compose up -d
```
把 `UPLOAD_LOCATION` 与数据库目录都纳入备份；升级前先读 release notes，项目迭代快，可能有破坏性变更。

### Paperless-ngx
```bash
bash -c "$(curl --location --silent --show-error https://raw.githubusercontent.com/paperless-ngx/paperless-ngx/main/install-paperless-ngx.sh)"
```
先阅读脚本再执行。把扫描件放入 consume 目录即自动 OCR；OCR 语言在配置里设置（如 `PAPERLESS_OCR_LANGUAGE=chi_sim+eng`）。

### Uptime Kuma
```bash
docker run -d --restart=always -p 3001:3001 -v uptime-kuma:/app/data --name uptime-kuma louislam/uptime-kuma:2
```
访问 `http://localhost:3001` 创建管理员，添加 HTTP 监控与通知渠道。监控器应部署在被监控服务之外的机器上。

### Syncthing
```bash
brew install syncthing && syncthing     # 网页界面 http://127.0.0.1:8384
```
两台设备互相添加设备 ID，共享一个测试文件夹，再试一次删除，观察删除如何同步。需要备份时开启文件版本控制，并另做真正的备份。

<a name="learning"></a>
## 学习

- **LLMs-from-scratch**：`git clone https://github.com/rasbt/LLMs-from-scratch`，按章节顺序跑 notebook，每章先用极小输入打印张量形状。
- **hello-algo**：在线阅读，读完一节关掉页面，自己默写并为边界（空数组、单元素、重复值）写 3 个测试。
- **coding-interview-university**：先按目标岗位删减清单，设定每周章节数，勾选记录进度。
- **rustlings**：`cargo install rustlings && rustlings init && cd rustlings && rustlings`，卡住时先读报错，再看官方 Book 对应章节。

<a name="docs"></a>
## 文档与图解

### Pandoc
```bash
brew install pandoc
pandoc report.md -o report.docx
pandoc report.md -o report.html --standalone --toc
pandoc report.md -o report.docx --reference-doc=template.docx   # 套用公司样式
pandoc report.md -o report.pdf --pdf-engine=xelatex -V CJKmainfont="Noto Serif CJK SC"   # 中文 PDF 需要字体与引擎
```

### Excalidraw
打开 [excalidraw.com](https://excalidraw.com)，保存为 `.excalidraw`（可编辑源文件）并提交到仓库；导出 PNG 时勾选“嵌入场景”，之后仍可回导编辑。

### drawDB
在线或本地运行；设计表后选择目标方言导出 SQL，再检查主键、外键、索引和默认值。

### Mermaid
````markdown
```mermaid
sequenceDiagram
  User->>API: POST /login
  API->>DB: 查询用户
  DB-->>API: 用户记录
  API-->>User: 200 + token
```
````
本地预览：`npx -p @mermaid-js/mermaid-cli mmdc -i diagram.mmd -o diagram.svg`。GitHub 直接渲染，但版本可能落后于最新语法。

<a name="workflows"></a>
## 组合工作流

**1. 接手陌生仓库（15 分钟）**
```bash
rg --files | head -50                         # 看结构
rg -n "TODO|FIXME" | head -30                 # 已知问题
rg -n "错误关键字" -C 3                        # 追踪一个具体错误
lazygit                                       # 浏览近期改动
```

**2. 优化一个慢命令并证明变快**
`hyperfine --warmup 3 '旧命令' '新命令'` → 保存 `--export-markdown` 结果贴进 PR。

**3. 分析一堆 CSV 并发布成可查询网页**
`duckdb` 清洗并导出 Parquet/SQLite → `sqlite-utils insert` → `datasette` 发布（确认无私有数据）。

**4. 会议录音到纪要（全程本地）**
`ffmpeg` 转 16k wav → `whisper-cli` 出文本 → `llm "提炼决议和待办" < transcript.txt`（用本地模型则数据不出机器）。

**5. PDF 报告转可编辑文档**
`docling file.pdf --to md` → 人工抽查表格 → `pandoc out.md -o out.docx`。

**6. 上线前冒烟**
Playwright 跑登录/支付主路径 → MSW 补超时与 4xx/5xx → k6 对 staging 做 30 秒阈值检查。
