# dev-cleanup：开发环境一键清理脚本

> 帛书·四十八:「为道者日损, 损之又损, 以至于无为, 无为而无不为.」

---

## 〇 · 序

开发环境的熵增是无声的。`node_modules` 悄悄涨到 2GB, Docker volumes 里
堆着三个月前的调试镜像, `~/Library/Caches` 下藏着早已卸载的工具留下的
配置碎片。写代码的人每天清理代码——删注释、去冗余、抽函数——但很少清理
自己写代码的那台机器。

清理不是"删东西"。清理是问"哪些东西真的还需要"。这两个问题的答案
完全不同。

---

## 三 · 胴

```bash
#!/usr/bin/env bash
# dev-cleanup.sh — 开发环境一键清理
# 用法: ./dev-cleanup.sh [--dry-run] [--aggressive]

set -euo pipefail

DRY_RUN=false
AGGRESSIVE=false
TOTAL_SAVED=0

for arg in "$@"; do
  case $arg in
    --dry-run) DRY_RUN=true ;;
    --aggressive) AGGRESSIVE=true ;;
  esac
done

log()  { echo "[$(date +%H:%M:%S)] $*"; }
size() { du -sh "$1" 2>/dev/null | cut -f1 || echo "0"; }

# ── 1. Node 生态 ──────────────────────────────────────────

log "Scanning node_modules older than 30 days..."

find . -maxdepth 4 -name "node_modules" -type d \
  -not -path "*/current-project/*" \
  -mtime +30 | while read -r dir; do
    s=$(du -sh "$dir" 2>/dev/null | cut -f1)
    if $DRY_RUN; then
      log "  [DRY] Would remove $dir ($s)"
    else
      rm -rf "$dir"
      log "  Removed $dir ($s)"
    fi
done

# ── 2. Docker 残留 ────────────────────────────────────────

log "Cleaning Docker..."

DOCKER_BEFORE=$(docker system df --format '{{.Size}}' 2>/dev/null | head -1 || echo "0")

if $DRY_RUN; then
  log "  [DRY] Would run: docker system prune -f"
  log "  [DRY] Would run: docker volume prune -f"
else
  docker system prune -f > /dev/null 2>&1
  if $AGGRESSIVE; then
    docker volume prune -f > /dev/null 2>&1
    docker builder prune -f > /dev/null 2>&1
  fi
fi

DOCKER_AFTER=$(docker system df --format '{{.Size}}' 2>/dev/null | head -1 || echo "0")
log "  Docker reclaimable: $DOCKER_BEFORE -> $DOCKER_AFTER"

# ── 3. 系统缓存 ───────────────────────────────────────────

log "Scanning system caches..."

CACHE_DIRS=(
  "$HOME/Library/Caches"
  "$HOME/.cache"
  "/tmp"
)

for dir in "${CACHE_DIRS[@]}"; do
  if [ -d "$dir" ]; then
    count=$(find "$dir" -type f -mtime +60 2>/dev/null | wc -l)
    log "  $dir: $count files older than 60 days"
  fi
done

# ── 4. Homebrew (macOS) ───────────────────────────────────

if command -v brew &>/dev/null; then
  log "Homebrew maintenance..."
  if $DRY_RUN; then
    log "  [DRY] Would run: brew cleanup"
  else
    brew cleanup > /dev/null 2>&1
    log "  brew cleanup done"
  fi
fi

# ── 5. Git 垃圾回收 ──────────────────────────────────────

log "Running git gc on repos modified > 30 days ago..."

find . -maxdepth 3 -name ".git" -type d \
  -not -path "*/current-project/*" | while read -r gitdir; do
  repo=$(dirname "$gitdir")
  last_mod=$(stat -f %m "$repo" 2>/dev/null || echo 0)
  now=$(date +%s)
  if [ $((now - last_mod)) -gt $((30 * 86400)) ]; then
    if $DRY_RUN; then
      log "  [DRY] Would run: git -C $repo gc"
    else
      git -C "$repo" gc --quiet 2>/dev/null
      log "  git gc: $repo"
    fi
  fi
done

# ── 总结 ──────────────────────────────────────────────────

log ""
log "=== Cleanup complete ==="
log "Tip: run with --dry-run first to preview"
log "Tip: add --aggressive to include Docker volumes"
```

### 使用方法

```bash
# 预览（不删除任何东西）
./dev-cleanup.sh --dry-run

# 标准清理
./dev-cleanup.sh

# 激进清理（含 Docker volumes）
./dev-cleanup.sh --aggressive
```

### 为什么只清理 30 天以前的

30 天是一个足够长的阈值：最近一个月你在用的项目, 它的 `node_modules` 和
git repo 都有活跃的修改——不应该碰。超过 30 天没碰的东西, 如果以后还需要,
重新 `npm install` 或 `git clone` 的成本远低于让它们一直占着磁盘。

`--dry-run` 不是可选的附加功能——它是这个脚本的默认使用方式。任何自动化
清理都应该先预览, 再执行。

---

## 收

这个脚本不解决任何"大问题"。它做的事情都很小——删几个 `node_modules`,
清一下 docker, 跑一跑 git gc。但这些小事不做, 三个月后你的开发环境
会变成一个不知道什么东西占了 50GB 的黑箱。定期清理不是洁癖, 是让环境
保持透明。知道自己机器上有什么, 比机器上有多少空间重要得多。
