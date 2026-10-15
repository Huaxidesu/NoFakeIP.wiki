# CLI 使用说明

回 [Wiki 首页](Home) · 相关：[开发指南](开发指南) · [DNS 测速原理](DNS测速原理)

---

## 一、它是什么

`nofakeip` 是核心引擎的**命令行入口**：无界面依赖、可管道化、输出可被脚本消费。

二进制名 `nofakeip`（Windows 上是 `nofakeip.exe`）。

与图形界面**共用同一份数据库和配置** ——
命令行执行测试后，打开界面即可查看结果，反之亦然。

---

## 二、全局参数

```
nofakeip [全局参数] <子命令>
```

| 参数 | 说明 |
|---|---|
| `-v, --verbose` | 详细日志（`-vv` 更详细） |
| `-q, --quiet` | 只输出结果，抑制进度信息 |
| `--json` | JSON 输出（结构稳定，见第七节） |
| `--db <路径>` | 指定 SQLite 数据库（默认用户数据目录） |
| `--timeout <秒>` | 单次查询超时，默认 5 |
| `--rounds <N>` | 每服务器轮次，默认 3 |
| `--concurrency <N>` | 并发上限，默认 16 |
| `--online-geo` | 启用在线 IP 归属地查询（**默认关闭**） |
| `--fake-ip-range <CIDR>` | Fake-IP 段，默认 `198.18.0.0/15` |
| `-h, --help` | 帮助 |
| `-V, --version` | 版本号 |

---

## 三、九个子命令

### 3.1 `scan` —— 单 / 多域名快速扫描（最常用）

```bash
nofakeip scan <域名>... [选项]
```

| 选项 | 说明 |
|---|---|
| `--servers <名称,名称>` | 只测指定节点（名称模糊匹配） |
| `--all` | 测试全部已启用节点 |
| `--no-detect` | 跳过污染检测，只测速 |

输出示例：

```
$ nofakeip scan google.com

域名: google.com            分类: GLOBAL (0.95, 规则库)
────────────────────────────────────────────────────────
服务器           协议   延迟      状态    返回 IP
Cloudflare DoH   DoH    120ms     正常    142.250.72.4
Google DoH       DoH    132ms     正常    142.250.72.4
阿里 DNS         DoH     20ms     正常    243.185.187.39
────────────────────────────────────────────────────────
污染风险: 高       Fake-IP: 正常
  证据: 阿里 DNS 返回已知污染 IP 243.185.187.39
        国内/国外解析结果无交集

Recommendation:
  google.com → Cloudflare DoH (120ms)
```

> 表格用等宽对齐，中文按 2 个字符宽度计算。

### 3.2 `bench` —— 批量测速

```bash
nofakeip bench --file domains.txt [--out result.csv] [选项]
```

| 选项 | 说明 |
|---|---|
| `--file <路径>` | 域名列表，一行一个，`#` 开头为注释 |
| `--domains "a.com,b.com"` | 或者直接在参数里给 |
| `--out <路径>` | 导出 CSV |
| `--workers <N>` | 并发域名数，默认 4 |

输出：进度条 + 各节点平均延迟排名汇总表。

### 3.3 `classify` —— 查看域名分类

```bash
nofakeip classify <域名>...
```

输出：

```
github.com  →  GLOBAL  (0.95, local_rule, matched=github.com)
```

### 3.4 `detect` —— 污染 / Fake-IP 检测

```bash
nofakeip detect <域名>... [--all]
```

输出污染风险、Fake-IP 状态、逐条证据。判定逻辑见 [域名检测与污染判定](域名检测与污染判定)。

### 3.5 `report` —— 生成报告

```bash
nofakeip report [--domain <域名>] [--out report.md] [--format md|json|csv] [--full]
```

- 未指定 `--domain` 时，基于**最近一次批量测速结果**生成汇总报告；
- `--format md`（默认）输出 Markdown；`json` 输出稳定 JSON 契约；`csv` 输出测速明细表；
- 未指定 `--out` 时输出到标准输出。

### 3.6 `data` —— 规则数据更新

```bash
nofakeip data list                 # 查看各数据源状态（是否已更新、条目数、更新时间）
nofakeip data update               # 更新默认数据源
nofakeip data update china_domains # 更新指定数据源
nofakeip data update --all         # 更新全部（含大文件）
```

更新失败时会**保留本地已有数据**，并以非 0 退出码返回。

### 3.7 `dns` —— DNS 节点管理

```bash
nofakeip dns list [--all]                # 默认只列已启用
nofakeip dns add <SPEC> [--name 名称] [--region china|global]
nofakeip dns remove <名称|ID>
nofakeip dns enable <名称|ID>
nofakeip dns disable <名称|ID>
nofakeip dns import <文件> [--format json|txt]
nofakeip dns export <文件> [--format json|txt]
```

`SPEC` 的写法：

```
223.5.5.5                              → UDP，补 53 端口
tcp://8.8.8.8                          → TCP
tls://1.1.1.1:853                      → DoT
1.1.1.1@853#cloudflare-dns.com         → DoT，SNI
https://dns.alidns.com/dns-query       → DoH
doh://dns.quad9.net                    → DoH，自动补全
```

### 3.8 `history` —— 历史记录

```bash
nofakeip history [--domain <域名>] [--limit 20] [--risk high]
```

### 3.9 `doctor` —— 环境自检

```bash
nofakeip doctor
```

检查 7 项，每项输出 ✅ / ⚠️ / ❌ 并给出建议：

1. 数据目录是否可写；
2. SQLite 能否打开、schema 版本是否匹配；
3. 内置规则文件能否加载（条目数 > 0）；
4. 是否至少有一个内置节点可达；
5. **本机是否处于 Fake-IP 环境**（查询已知域名，看是否返回 `198.18.0.0/15`）；
6. 系统时间是否正常（证书校验依赖时间准确）；
7. 规则数据版本（内置 vs 已更新）。

> 遇到任何「结果异常」的情况，**先执行此命令**。

---

## 四、退出码

CLI 的退出码是稳定的，可以直接用于脚本判断：

| 码 | 含义 |
|---|---|
| `0` | 成功 |
| `1` | 通用错误（参数非法、IO 失败） |
| `2` | 无可用 DNS 服务器 |
| `3` | 目标域名全部测试失败 |
| `4` | 检测到高污染风险（仅当 `--fail-on-pollution` 时） |
| `5` | 数据库错误 |

> 退出码 3 / 4 让 CLI 可以作为**网络健康检查**用于定时任务。

---

## 五、常见用法

```bash
# 1. 环境自检
nofakeip doctor

# 2. 快速看某域名
nofakeip scan github.com

# 3. 批量测速并导出 CSV
nofakeip bench --file domains.txt --out result.csv

# 4. 生成诊断报告
nofakeip report --out report.md

# 5. 更新规则数据
nofakeip data update

# 6. 查看历史
nofakeip history --limit 10

# 7. 接入脚本：提取风险等级
nofakeip scan google.com --json | jq '.reports[0].risk'
```

---

## 六、跨平台注意事项

| 平台 | 行为 |
|---|---|
| Windows | 自动将控制台切换到 UTF-8 代码页，中文显示正常；若终端不支持 UTF-8，降级为纯 ASCII 输出 |
| Windows | `--out` 路径支持中文 |
| Linux | 非 TTY 时**自动关闭 ANSI 颜色** |
| 全部 | 管道 / `--quiet` 时**禁用进度条**，避免污染输出 |
| 全部 | CSV 带 UTF-8 BOM，用 Excel 打开中文显示正常 |

---

## 七、JSON 输出契约（稳定）

`--json` 把**一整段 JSON** 输出到标准输出，日志走标准错误，因此可以安全地管道给 `jq`。

```json
{
  "version": 1,
  "tool": "nofakeip",
  "engine": "0.1.0",
  "command": "scan",
  "generated_at": "2026-10-14T02:00:00Z",
  "results": [ /* 各域名的测速结果 */ ],
  "reports": [ /* 各域名的污染检测报告 */ ],
  "recommendation": { /* 推荐结论 */ }
}
```

**稳定性承诺**：

- 字段**只增不减**；新增字段一定是可选的；
- `results` 顺序与输入域名顺序一致，`reports` 与之逐项对应；
- **错误不写进 JSON**，用退出码 + 标准错误表示。

基于此结构编写的脚本可长期依赖该格式，不会因版本升级而失效。

---

## 八、CSV 列顺序（固定）

```
domain,region,server_name,protocol,ok,avg_ms,min_ms,max_ms,p95_ms,connect_ms,tls_ms,query_ms,ttl,rcode,answers,score,error
```

- `answers` 多个值用 `|` 分隔；
- `ok=false` 时数值列留空，`error` 填失败原因；
- 编码 UTF-8 带 BOM。

列的含义见 [DNS 测速原理](DNS测速原理)。

---

## 九、典型的自动化用法

### 每天定时检查网络健康

```bash
#!/bin/bash
# 退出码非 0 说明有问题
nofakeip scan github.com --no-detect --json > /tmp/nfi.json
case $? in
  0) echo "正常" ;;
  2) echo "警告：没有可用的 DNS 节点" ;;
  3) echo "警告：目标域名全部测试失败" ;;
  *) echo "错误：退出码 $?" ;;
esac
```

### 找出当前最快的国内节点

```bash
nofakeip scan github.com --all --json \
  | jq -r '.recommendation.china | "\(.name)  \(.avg_ms)ms  评分 \(.score)"'
```

### 批量检测一批域名，筛出高风险项

```bash
echo "github.com
google.com
example.com" > domains.txt

nofakeip bench --file domains.txt --out /tmp/bench.csv
nofakeip scan $(cat domains.txt | tr '\n' ' ') --json \
  | jq -r '.reports[] | select(.risk=="high") | "\(.domain)  \(.findings[0].message)"'
```

### 提取某节点的分段耗时

```bash
nofakeip scan github.com --json \
  | jq '.results[0].results[] | {name: .server_name, connect: .connect_ms, tls: .tls_ms, query: .query_ms}'
```

---

## 十、与图形界面版的关系

| 项 | 界面版 | CLI |
|---|---|---|
| 数据库 | 同一个 | 同一个 |
| 配置（节点、参数） | 共享 | 共享 |
| 适用场景 | 日常查看、导出报告 | 脚本、定时任务、服务器 |
| 平台 | Windows / Linux / Android | Windows / Linux / macOS |

> Android 上没有 CLI（CLI 是独立编译的 zip 包，不带界面）。
