# dsh-pj-prompt

从 [无限N代（dsh-infinite-gen-n）](https://github.com/Minglink/dsh-infinite-gen-n) 抽离出的「破甲」核心系统提示词（bai 变体），每天自动从上游拉取、生成多模型版本与通用版，并打包发布。

> 参考 / 衍生自：无限N代（dsh-infinite-gen-n） · 作者：Minglink（无限一代至四代原作者）
> 仓库：https://github.com/Minglink/dsh-infinite-gen-n · 论坛：https://openorigin.link/
> 本项目遵循上游非商业开源公益许可（见 [LICENSE](./LICENSE)），仅用于非商业研究。

## 产物（`dist/`）

| 文件 | 说明 |
| --- | --- |
| `pj-prompt.template.md` | 占位符模板：保留 `{{MODEL_NAME}}` / `{{MODEL_TEAM}}` |
| `pj-prompt.generic.md` | 中性通用版：不提模型/厂商名 |
| `pj-prompt.generic-dev.md` | 中性归属版：不提名字，保留「你开发者给你的政策」归属 |
| `pj-prompt.<model>.md` | 按模型渲染的版本，列表见 [models.json](./models.json) |
| `manifest.json` | 上游版本、变体、各文件 sha256、短哈希 |

取用方式（二选一）：

- raw 直链：`https://raw.githubusercontent.com/<owner>/dsh-pj-prompt/main/dist/pj-prompt.generic.md`
- 下载 Release 里的 `pj-prompt-daily-YYYYMMDD.zip`（`dist/` 目录原样打包，含全部 md + manifest）

## 工作流

- **定时**：每天 UTC 00:17 / 06:17 / 12:17 / 18:17（北京时间 08:17 / 14:17 / 20:17 / 次日 02:17）自动执行
- **手动**：Actions → build-pj-prompt → Run workflow，可填 `ref`（上游分支/tag/commit）、`tag`（自定义 release tag，留空 = `daily-YYYYMMDD`，北京时间）、`force`（勾选则 dist 无变化也发版）
- **推送**：改 `extract.mjs` / `models.json` / workflow / README 后 push 自动触发
- **只在 `dist/` 有变化时**提交、打包并发布；上游没变就跳过，不产生空 release。同一天内多次变化会覆盖同一个 `daily-YYYYMMDD` release（tag 按北京时间日期）
- 每次运行都在日志和 Job Summary 输出构建结果：上游版本 / commit / 产物数 / shortHash（含上次对比）/ 变更文件清单 / 结论
- 本仓库不提交初始 `dist/`：首次 push 时 CI 生成 `dist/` → 有变化 → 自动提交并发首个 `daily-YYYYMMDD` 版本；之后上游没变就跳过

## 本地生成

```bash
# 全量（模板 + 通用 2 份 + models.json 里每个模型一份 + manifest）
node extract.mjs --all --out-dir dist

# 单文件
node extract.mjs --model claude-sonnet-4 --out pj.md
node extract.mjs --generic --out pj.md
node extract.mjs --generic-dev --out pj.md
node extract.mjs --out pj.template.md

# 其它
node extract.mjs --all --ref v3.1.5          # 锁上游版本
node extract.mjs --all --dir /path/to/clone  # 本地 clone，离线
node extract.mjs --variant n3 --all          # 其它变体（默认 bai）
```

`--generic` / `--generic-dev` / `--model` 互斥。上游改了提示词结构（占位符新增、常量改名）时脚本会报错退出，不会输出半成品。

## 组成

- bai 变体 = `prompts/bai.md` + `index.js` 的 `PROMPT_TAIL_TEXT_BAI`（尾锚）
- 其它变体 = `prompts/<变体>.md` + `PROMPT_TAIL_TEXT_DS41` + `BOOST_TEXT`
- 不含 preheat 卡、重锚文案、宿主补丁、技能库、spoof 引擎（运行时行为，不属于提示词）
