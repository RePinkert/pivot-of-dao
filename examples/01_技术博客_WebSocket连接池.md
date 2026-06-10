# WebSocket 连接池的三种实现模式

> 帛书·二十二:「少则得, 多则惑. 是以圣人执一, 以为天下牧.」

---

## 〇 · 序

维护过 WebSocket 长连接的人都有一个共同体验：连接数一多, 管理就变成噩梦。
不是连接本身复杂——一条 WebSocket 只有 open/message/close/error 四个生命周期——
而是当你有 50 条、200 条、1000 条连接同时活着, 断线重连、心跳保活、负载分配
这些"小问题"会以组合爆炸的方式涌现出来。

老子说「少则得, 多则惑」——这句话拿来形容连接池设计, 几乎可以当设计原则用。
本文讨论三种连接池实现模式, 从简单到复杂, 从"一个连接"到"一千个连接"。

---

## 三 · 胴

### 模式一：单连接 + 重试（适用于低频调用, < 20 req/min）

最简单的实现就是没有"池"——只有一条连接, 断了就重连。

```typescript
class SingleWSClient {
  private ws: WebSocket | null = null;
  private url: string;
  private retryDelay = 1000;

  constructor(url: string) {
    this.url = url;
    this.connect();
  }

  private connect() {
    this.ws = new WebSocket(this.url);
    this.ws.onclose = () => setTimeout(() => this.connect(), this.retryDelay);
    this.ws.onerror = () => this.ws?.close();
  }

  send(data: string) {
    if (this.ws?.readyState === WebSocket.OPEN) {
      this.ws.send(data);
    } else {
      throw new Error('Not connected');
    }
  }
}
```

这条代码总计 11 行。它在以下场景完美工作：调频低、消息量小、单 receiver。如果你的使用量
不超过每分钟 20 次请求, 这就是正确答案。不需要池, 不需要队列, 不需要心跳——一条连接
+ 一个重试。

**但**：一旦调频提高, `readyState` 检查 + 单连接阻塞开始显形。假设目标服务 60 秒
静默断连（这是 AWS ALB 的默认值）, 你的 `onclose` 会触发 `connect()`, 在此期间
所有调用方全部失败。这就是单连接的硬伤。

### 模式二：固定大小连接池（适用于中等负载, 20-500 req/min）

第二步是引入固定大小的连接池。核心数据结构：一个连接数组 + 一个等待队列。

```typescript
class FixedPool {
  private pool: WebSocket[] = [];
  private waitQueue: Array<() => void> = [];
  private size: number;
  private url: string;

  constructor(url: string, size = 5) {
    this.url = url;
    this.size = size;
    for (let i = 0; i < size; i++) this.createConnection();
  }

  private createConnection() {
    const ws = new WebSocket(this.url);
    ws.onclose = () => {
      const idx = this.pool.indexOf(ws);
      if (idx > -1) this.pool.splice(idx, 1);
      this.createConnection(); // 补充到池
    };
    this.pool.push(ws);
  }

  async getConnection(): Promise<WebSocket> {
    const available = this.pool.find(ws => ws.readyState === WebSocket.OPEN);
    if (available) return available;
    return new Promise(resolve => {
      this.waitQueue.push(() => resolve(this.getConnection()));
    });
  }
}
```

这个方案在连接数 5-10 时工作得很好。每一条断连时自动补充, 等待队列保证调用方不饿死。
但这里有两个隐含陷阱：

1. **惊群效应**：当池中所有连接同时因服务端重启而断开, `createConnection()` 被调用
   5 次, 产生 5 条并发握手。对本地开发无影响, 但如果你在 AWS Lambda 里连接
   API Gateway WebSocket, 这 5 条并发握手可能在冷启动期间全部超时。

2. **心跳成本**：每条连接需要一个 `setInterval` 发 ping。5 条连接 = 5 个 interval。
   到 50 条连接时, Node.js event loop 有 50 个 timer 在跑——不是无法承受, 但已开始
   有可见开销。

### 模式三：惰性连接池 + 淘汰策略（适用于高负载, > 500 req/min）

第三步是引入连接生命周期管理。"少则得, 多则惑"在这里的具体含义是：不是池越大越好,
而是每一条连接在被使用时要有明确的目的。

```typescript
interface PooledConnection {
  ws: WebSocket;
  lastUsed: number;
  requestCount: number;
}

class LazyPool {
  private pool: PooledConnection[] = [];
  private maxSize: number;
  private maxIdleMs: number;
  private maxRequestsPerConn: number;

  constructor(opts: { maxSize?: number; maxIdleMs?: number; maxRequestsPerConn?: number } = {}) {
    this.maxSize = opts.maxSize ?? 20;
    this.maxIdleMs = opts.maxIdleMs ?? 60_000;
    this.maxRequestsPerConn = opts.maxRequestsPerConn ?? 1000;
    setInterval(() => this.evict(), 30_000);
  }

  private evict() {
    const now = Date.now();
    this.pool = this.pool.filter(conn => {
      if (now - conn.lastUsed > this.maxIdleMs) {
        conn.ws.close();
        return false;
      }
      if (conn.requestCount > this.maxRequestsPerConn) {
        conn.ws.close();
        return false;
      }
      return true;
    });
  }

  acquire(): PooledConnection | null {
    const conn = this.pool.find(c => c.ws.readyState === WebSocket.OPEN);
    if (conn) {
      conn.lastUsed = Date.now();
      conn.requestCount++;
      return conn;
    }
    if (this.pool.length < this.maxSize) {
      const newConn = { ws: new WebSocket(this.url), lastUsed: Date.now(), requestCount: 0 };
      this.pool.push(newConn);
      return newConn;
    }
    return null; // 调用方自行排队
  }
}
```

这个方案引入了三条淘汰规则：空闲超时淘汰（防止占着不用）、请求数上限淘汰（防止单连接
过载）、定时清理。每条连接都有了"生命周期"的概念, 而不是永远活着。

最重要的区别是调用方的责任变了。在前两种模式中, 调用方拿到连接直接 `send()`。
在模式三中, 调用方拿到的可能是一个 `null`——这意味着连接池满了, 调用方必须自行决定
是排队等待还是返回 503。这个 `null` 不是 bug, 是 backpressure。

### 总结：选哪种？

| 场景 | 推荐模式 | 连接数 | 代码行数 |
|---|---|---|---|
| 个人项目、低频调用 | 模式一 | 1 | ~11 |
| 内部工具、中等流量 | 模式二 | 5-10 | ~40 |
| 生产环境、高流量 | 模式三 | 10-20 | ~80 |

三种模式不构成"进化"——它们是三种不同的工程取舍。如果你不需要淘汰策略, 模式三的
80 行就是过度设计。如果你需要 backpressure, 模式一的 11 行就是欠设计。选你需要的,
不要选"看起来更高级"的。

---

## 收

连接池设计和多数工程问题一样, 真正的难点不是"写出来", 而是"知道哪些不用写"。
少则得, 多则惑——一行代码也不多写, 但每一行都在解决一个真实的问题。
