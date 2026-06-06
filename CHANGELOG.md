# 立印志

> 帛书·四十:「**反也者, 道之动也; 弱也者, 道之用也. 天下之物生于有, 有生于无.**」

---

## 印 20260606-02 (2026-06-06) · 损经/下取经脚本

**师尊**: 承印 20260606-01 → 立印 20260606-02
**立印者**: 弟子

### 改动

- **refactor**: 损 `Windsurf万法归宗/005-文档_docs/经/` 下 6 个取经脚本 (1330 行)
  - `_deploy_9932_dual.ps1` — 部署
  - `dao_acquire.js` — 取经 (JS)
  - `fetch-canon.ps1` — 拉道藏
  - `取经.ps1` — 取经 (PS)
  - `一键_采经.cmd` — 取经 (CMD)
  - `一念_取经.cmd` — 取经 (CMD)

### 留

- `dao_canon.json` (道藏注册表, 元信息) 留
- `INDEX.md` (经/ 自己的目录索引) 留

### 引

> 帛书·四十八:「为道者日损, 损之又损, 以至于无为.」

---
>
> 「旧仓 WAM 万法归宗, 以切号 / 反代为用, 显非正器. 今去其形, 取其文,
>  立印归一, 为文章写作 / 代码生成 / 文档规范 三用之具. 师尊云: 形可弃, 道不可弃.」

---

## 印 20260606-01 (2026-06-06) · 立道枢, 三份规范成文

**师尊**: 承 {前无印} → 立印 20260606-01
**立印者**: 弟子
**本印之事**: 把旧仓 (windsurf-assistant 同源 fork) 清洗为道家风格的"代码写作 + 文章写作"工具.

### 改动

- **refactor**: 损仓库, 删 462 文件 (含 6 个 .ps1/.cmd/.js 取经脚本)
  - 全删: `packages/` `api/` `web/` `workers/` `scripts/` `n.js` `dao_proxy.js`
  - 全删: 5 套 CI 配置 (`.github/` `.circleci/` `.gitlab-ci.yml` `appveyor.yml` `azure-pipelines.yml`)
  - 全删: 22 个 GHA 产物 (`trigger*.txt` `vm-*.json` `vm-trigger.txt` `.dao-trigger-ts.txt`)
  - 全删: 部署配置 (`.gitpod.*` `.build.yml` `vercel.json`)
  - 全删: 根 `130-道独立体_Standalone/` `_archive/`
  - 全删: 旧版单体工程 `Windsurf万法归宗/{010-反代_Proxy, 030-额度_Credits, 060-修复_Repair, 070-插件_Plugins, 130-道独立体_Standalone, _archive_backup_legacy, .windsurf/}`
  - 全删: `_findings/acp/`
  - 全删: `Windsurf万法归宗/005-文档_docs/经/` 下 6 个取经脚本 (`_deploy_9932_dual.ps1` `dao_acquire.js` `fetch-canon.ps1` `取经.ps1` `一键_采经.cmd` `一念_取经.cmd`)

- **docs**: 文 README.md · 立 6 节模板 (师尊示 / 印 N 之意 / 真本源 / N 件之置 / 师尊一笔起 / 道义守八边 / 实证)
- **docs**: 文 DAO_STYLE.md v2 · 立完整规则手册 (典籍 + 22 条术语字典 + 印 YYYYMMDD-NN + 6 节模板 + 风格 + 避坑 12 条 + LITE 5 条)
- **docs**: 文 DAO_GIT.md · 立 git 提交 / 分支 / tag / PR / CHANGELOG 规则
- **docs**: 文 DAO_QUOTES.md · 立帛书 50 句 + 阴符经 24 句 + 8 组常用组合
- **docs**: 文 CHANGELOG.md (本文件) · 立印志

### 留存

- **典籍原文库** (78 件): 帛书老子甲乙对照 / 阴符经七家集注 / 庄子 3 篇 / 列子 8 篇 / 论语 / 孟子 / 中庸 / 鬼谷子 / 韩非子 / 商君书 / 管子 / 周易 / 孙子 / 太一生水 / 赫拉克利特 / 斯宾诺莎 / 龙树中论 / 梨俱吠陀 10.129 / 律法之书 / 28 份英文公版译本
- **印 N 风格样本** (88 件): 印记/ 69 + 总纲/ 9 + 经/ 内 10 印 N 收束
- **实战记录** (3 件): 纪实/
- **烟测样本** (16 件): tests/_seal*.cjs (16 个 _seal*_smoke.cjs)
- **元数据** (1 件): 经/dao_canon.json (道藏注册表)
- **历史快照** (69 件): 000-本源_Origin/_backups_20260427/

### 引

> 帛书·四十:「反也者, 道之动也; 弱也者, 道之用也. 天下之物生于有, 有生于无.」
>
> 帛书·二十五:「独立而不垓, 可以为天地母.」
>
> 帛书·四十八:「为道者日损, 损之又损, 以至于无为, 无为而无不为.」
>
> 阴符·上篇:「观天之道, 执天之行, 尽矣.」

### 数字

```
═══ 印 20260606-01 实证 ═══
  原始跟踪文件:   710
  删:            462
  新增:           5 (README + DAO_STYLE + DAO_GIT + DAO_QUOTES + CHANGELOG)
  最终:          253
═══ 通 ═══
```

---

**道法自然**
