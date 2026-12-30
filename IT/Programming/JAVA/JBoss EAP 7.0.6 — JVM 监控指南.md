## 1. 目标与监控方式

本文档描述如何使用 JBoss HTTP Management API 监控运行在 JBoss EAP 7.0.6 上的 Java 应用程序。

采集方式如下：

- **JBoss Management API**：监控系统使用的 HTTP 接口。
- **Platform MBean**：暴露标准 JVM MXBean 信息的管理模型，包括内存、垃圾回收、运行时和线程。
- **Zabbix**：定期采集所需属性、计算速率和利用率，并对触发器求值。
- **`jps` / `jcmd`**：用于进程发现和问题排查，不作为主要的持续监控接口。

> **术语说明：** JMX 是 Java 的管理技术/API，而 MBean 是被管理的对象和属性。JBoss 的 `platform-mbean` 资源通过 JBoss Management Model 暴露 JVM Platform MXBean 信息。在本方案中，Zabbix 通过 JBoss HTTP Management API 读取这些属性；对于同一组 JVM 指标，不需要额外建立独立的 JMX 连接器/采集路径。

关键点不在于 JMX 与 JBoss Management API 是相同的接口。它们是访问管理信息的不同路径。除非有特定需求，否则应避免同时通过这两条路径采集相同的 JVM 指标。

## 2. 环境信息

| 项目 | 值 |
|---|---|
| 主机名 | `czbmessappd01` |
| IP 地址 | `10.162.27.2` |
| 操作系统 | Linux EL 8.9 |
| JBoss 版本 | JBoss EAP 7.0.6.GA |
| JDK | Oracle JDK 1.8.0_144 |
| JVM | Java HotSpot 64-Bit Server VM |
| JBoss 安装目录 | `/data/app/jboss-eap` |
| 配置文件 | `standalone-full.xml` |
| 管理端口 | `9990` |
| 管理端点 | `http://10.162.27.2:9990/management` |
| GC 算法 | Parallel / Throughput Collector（并行/吞吐量收集器） |

### 2.1 JVM 启动参数

```shell
-Xms2048m
-Xmx8192m
-XX:MetaspaceSize=96M
-XX:MaxMetaspaceSize=256m
-Xloggc:/data/app/jboss-eap/standalone/log/gc.log
```

GC 日志轮转：

- 5 个文件
- 每个文件 3 MB

## 3. JBoss Management API

JBoss EAP 通过 Platform MBean 集成暴露 JVM 运行时信息。

### 3.1 认证

管理端点使用 HTTP Digest 认证。

```shell
curl --digest -u monitor http://127.0.0.1:9990/management
```

该命令会提示输入密码。

生产环境监控时，请使用专用的只读监控账号，妥善保管其凭据，并限制管理端口的网络访问。不要将端口 `9990` 暴露给不可信网络。

### 3.2 通用查询格式

```shell
curl --digest -s -u monitor \
  http://127.0.0.1:9990/management \
  -H 'Content-Type: application/json' \
  -d '{
    "operation": "read-resource",
    "address": [
      {"core-service": "platform-mbean"},
      {"type": "memory"}
    ],
    "include-runtime": true
  }'
```

使用对应的 `type` 地址读取所需资源。在支持的情况下，应一次请求相关资源，而不是为每个单独指标发起一次 HTTP 请求。

### 3.3 可用的 Platform-MBean 资源类型

在该服务器上发现以下资源类型：

| 资源类型 | 用途 |
|---|---|
| `buffer-pool` | JVM 直接缓冲区和映射缓冲区池 |
| `class-loading` | 已加载和已卸载的类 |
| `compilation` | JIT 编译统计 |
| `garbage-collector` | 垃圾回收统计 |
| `memory` | 堆内存和非堆内存 |
| `memory-manager` | 内存管理器信息 |
| `memory-pool` | Eden、Survivor、Old Gen、Metaspace 等 |
| `operating-system` | JVM 可见的操作系统信息 |
| `runtime` | JVM 版本、运行时间和启动参数 |
| `threading` | JVM 线程统计 |

**重要：** 这些资源类型存在于 Platform MBean 模型中，但不一定是可以通过对 `core-service=platform-mbean` 执行 `read-children-resources` 查询的子类型。请查看资源描述，并使用服务器实际支持的资源地址。

### 3.4 查看资源描述

```shell
curl --digest -s -u monitor \
  http://127.0.0.1:9990/management \
  -H 'Content-Type: application/json' \
  -d '{
    "operation": "read-resource-description",
    "address": [{"core-service": "platform-mbean"}],
    "recursive": true,
    "operations": true
  }' > /tmp/platform-mbean.json
```

由于响应是单行 JSON，建议使用 `jq` 进行结构化查看：

```shell
jq . /tmp/platform-mbean.json | grep -Ei \
  'memory-pool|garbage-collector|metaspace|eden|survivor|collection-count|collection-time'
```

## 4. 通过 Management API 可获取的 JVM 指标

### 4.1 运行时信息

资源地址：

```json
[
  {"core-service": "platform-mbean"},
  {"type": "runtime"}
]
```

查询：

```shell
curl --digest -s -u monitor \
  http://127.0.0.1:9990/management \
  -H 'Content-Type: application/json' \
  -d '{
    "operation": "read-resource",
    "address": [
      {"core-service": "platform-mbean"},
      {"type": "runtime"}
    ],
    "include-runtime": true
  }'
```

可获取的信息：

| 字段 | 说明 | 监控优先级 |
|---|---|---|
| `name` | JVM 进程名称和 PID | 推荐 |
| `vm-name` | JVM 实现 | 资产信息 |
| `vm-vendor` | JVM 厂商 | 资产信息 |
| `vm-version` | JVM 版本 | 资产信息 |
| `spec-version` | Java 规范版本 | 资产信息 |
| `uptime` | JVM 运行时间（毫秒） | **必需** |
| `start-time` | JVM 启动时间戳 | **推荐** |
| `input-arguments` | JVM 启动参数 | 诊断 / 资产信息 |
| `system-properties` | JVM 系统属性 | 诊断；避免采集敏感值 |

实测结果：

- Java HotSpot 64-Bit Server VM
- Oracle Corporation
- Java 1.8.0_144
- 配置：`standalone-full.xml`
- JVM 参数包含 `-Xms2048m` 和 `-Xmx8192m`

日常监控中，应采集 `uptime` 以检测意外重启。Java 版本和启动参数更适合作为资产信息或变更检测数据，而不是高频指标。

### 4.2 堆内存和非堆内存

资源地址：

```json
[
  {"core-service": "platform-mbean"},
  {"type": "memory"}
]
```

查询：

```shell
curl --digest -s -u monitor \
  http://10.162.27.2:9990/management \
  -H 'Content-Type: application/json' \
  -d '{
    "operation": "read-resource",
    "address": [
      {"core-service": "platform-mbean"},
      {"type": "memory"}
    ],
    "include-runtime": true
  }'
```

实测结果：

| 指标 | 实测值 |
|---|---:|
| 堆初始值 | 2 GiB |
| 堆已使用 | 1.257 GiB |
| 堆已提交 | 3.348 GiB |
| 堆最大值 | 7.11 GiB |
| 非堆已使用 | 177.9 MiB |
| 非堆已提交 | 193.2 MiB |
| 非堆最大值 | 1.484 GiB |
| 等待终结的对象数 | 0 |

堆使用率：

```text
Heap utilization = Heap used / Heap max * 100
                 ≈ 17.68%
```

堆已使用 / 已提交：

```text
Heap used / Heap committed * 100
≈ 37.55%
```

**说明：** 相对于最大值的堆使用率更适合用于容量评估和告警。已使用 / 已提交也可作为诊断指标，但已提交内存会根据 JVM 行为扩张或收缩。不要用它替代已使用 / 最大值。

非堆聚合最大值不等同于 Metaspace 最大值。应通过 Metaspace 自身的内存池资源进行监控。

### 4.3 线程

资源地址：

```json
[
  {"core-service": "platform-mbean"},
  {"type": "threading"}
]
```

查询：

```shell
curl --digest -s -u monitor \
  http://10.162.27.2:9990/management \
  -H 'Content-Type: application/json' \
  -d '{
    "operation": "read-resource",
    "address": [
      {"core-service": "platform-mbean"},
      {"type": "threading"}
    ],
    "include-runtime": true
  }'
```

实测结果：

| 指标 | 值 |
|---|---:|
| 当前线程数 | 265 |
| 峰值线程数 | 266 |
| 累计启动线程数 | 380 |
| 守护线程数 | 17 |
| 是否支持线程 CPU 时间 | 是 |
| 是否启用线程 CPU 时间 | 是 |

265 个线程本身并不必然异常。应监控其趋势，并调查持续增长、突然变化或接近应用/服务器线程上限的情况。

其他值得监控的线程指标（在暴露且有用的情况下）：

- 当前存活线程数
- 峰值线程数
- 累计启动线程数（累积值）
- 守护线程数
- 死锁线程数（如果可通过相关操作获取）
- 应用服务器工作线程池的活动、繁忙和排队数（JBoss 子系统指标，见第 7 节）

仅凭线程数无法判断请求处理线程是否已饱和。为此，还需要监控 JBoss 工作线程池和特定于应用的执行器线程池。

## 5. 内存池与垃圾回收

### 5.1 内存池结果

查询：

```shell
curl --digest -s -u monitor \
  http://10.162.27.2:9990/management \
  -H 'Content-Type: application/json' \
  -d '{
    "operation": "read-resource",
    "address": [
      {"core-service": "platform-mbean"},
      {"type": "memory-pool"}
    ],
    "recursive": true,
    "include-runtime": true
  }'
```

服务器返回以下内存池：

| 内存池 | 类型 | 已使用 | 最大值 | 峰值使用 |
|---|---|---:|---:|---:|
| `PS_Eden_Space` | 堆 | 1.34 GiB | 2.63 GiB | 2.08 GiB |
| `PS_Survivor_Space` | 堆 | 90 MB | 90 MB | — |
| `PS_Old_Gen` | 堆 | 187 MB | 5.73 GiB | — |
| `Metaspace` | 非堆 | 128 MB | 256 MB | — |
| `Compressed_Class_Space` | 非堆 | 16 MB | 1 GiB | — |
| `Code_Cache` | 非堆 | 45 MB | 240 MB | — |

对该快照的评估：

- **Eden：** 单次快照不足以判断是否存在问题。应持续观察分配和 Young GC 行为。
- **Survivor：** 在该快照中几乎已满，但仅凭这一点不一定异常。
- **Old Gen：** 该快照中当前使用率较低。
- **Metaspace：** 值得监控，因为其配置最大值为 256 MB。
- **Compressed Class Space：** 从该快照看暂无直接风险。
- **Code Cache：** 从该快照看暂无直接风险。

Metaspace 使用率：

```text
128 MB / 256 MB * 100 = 50%
```

不要根据单次快照就调高 `MaxMetaspaceSize`。应监控其随时间的增长，并在接近上限时排查类加载或类加载器泄漏问题。

**监控建议：** 对每个相关内存池，采集 `used`、`committed`、`max`，以及在有用时采集 `peak-usage`。仅当 `max` 是正数且有意义时才计算使用率。部分 JVM 内存池报告的最大值未定义（`-1` 或等价值）；不要用它做除法，也不要生成误导性的百分比。

对于该 JVM，优先级如下：

1. `PS_Old_Gen` 已使用 / 最大值
2. `Metaspace` 已使用 / 最大值
3. Eden 使用量和 Young GC 活动
4. Survivor 使用量作为辅助诊断信息
5. Code Cache 和 Compressed Class Space 作为较低优先级的容量指标

### 5.2 垃圾回收结果

查询：

```shell
curl --digest -s -u monitor \
  http://10.162.27.2:9990/management \
  -H 'Content-Type: application/json' \
  -d '{
    "operation": "read-resource",
    "address": [
      {"core-service": "platform-mbean"},
      {"type": "garbage-collector"}
    ],
    "recursive": true,
    "include-runtime": true
  }'
```

实测原始结果：

```json
{
  "outcome": "success",
  "result": {
    "name": {
      "PS_Scavenge": {
        "collection-count": 26,
        "collection-time": 741,
        "memory-pool-names": ["PS_Eden_Space", "PS_Survivor_Space"],
        "name": "PS_Scavenge",
        "valid": true
      },
      "PS_MarkSweep": {
        "collection-count": 1,
        "collection-time": 209,
        "memory-pool-names": ["PS_Eden_Space", "PS_Survivor_Space", "PS_Old_Gen"],
        "name": "PS_MarkSweep",
        "valid": true
      }
    }
  }
}
```

该 JVM 使用 Parallel / Throughput Collector，而不是 G1。

| 垃圾回收器 | 类型 | 回收次数 | 回收耗时 |
|---|---|---:|---:|
| `PS_Scavenge` | Young GC | 26 | 741 ms |
| `PS_MarkSweep` | Old / Full GC | 1 | 209 ms |

> **数据一致性说明：** 此前的笔记中还包含另一张表，显示 7 次 Young GC / 338 ms 和 1 次 Old GC / 209 ms。这与上面的原始响应（26 / 741 ms）不一致。本次快照应以原始响应为准，并在将其用作基线前重新查询确认。

评估：

- 该快照中 Young GC 活动看起来有限。
- 完成了一次老年代回收，耗时 209 ms。
- 仅凭这些数字不能说明存在持续的 GC 压力。

GC 的 `collection-count` 和 `collection-time` 是累积计数器。监控时应计算随时间的变化量，而不是把原始值当作速率。

推荐派生指标：

```text
Young GC frequency = increase in Young GC count / elapsed time
Full GC frequency  = increase in Full GC count / elapsed time
GC time ratio      = increase in total GC time / elapsed time * 100
Average GC duration = increase in GC time / increase in GC count
```

应使用能处理 JVM 重启和计数器重置的计数器增量逻辑。当次数增量为零时，不要计算平均值。

## 6. 应该监控哪些指标？

并非所有暴露的属性都需要成为 Zabbix 监控项。目标是在不采集大量低价值数据的前提下，监控服务健康、资源压力和性能退化的早期迹象。

### 6.1 必需 JVM 指标

这些应构成基础 JVM 模板。

| 类别 | 指标 | 建议的 Zabbix key | 监控原因 |
| --- | --- | --- | --- |
| 进程 | JVM 进程可用性 | `jvm.process.available` | 检测 JVM 进程退出 |
| 运行时 | JVM 运行时间 | `jvm.uptime` | 检测意外重启 |
| 堆 | 堆已使用 | `jvm.heap.used` | 跟踪存活堆内存消耗 |
| 堆 | 堆最大值 | `jvm.heap.max` | 容量参考 |
| 堆 | 堆使用率 | `jvm.heap.pused` | 检测堆内存压力 |
| 堆 | Old Gen 已使用 | `jvm.memory.pool.used[PS_Old_Gen]` | 检测长生命周期对象堆积 |
| 堆 | Old Gen 使用率 | `jvm.memory.pool.pused[PS_Old_Gen]` | 检测 Old Gen 压力 |
| 内存 | Metaspace 已使用 | `jvm.memory.pool.used[Metaspace]` | 检测类元数据增长 |
| 内存 | Metaspace 使用率 | `jvm.memory.pool.pused[Metaspace]` | 检测 Metaspace 耗尽风险 |
| GC | Young GC 次数 | `jvm.gc.count[PS_Scavenge]` | 计算 Young GC 频率 |
| GC | Old / Full GC 次数 | `jvm.gc.count[PS_MarkSweep]` | 检测 Full GC 活动 |
| GC | GC 耗时 | `jvm.gc.time[*]` | 计算 GC 时间占比 |
| 线程 | 存活线程数 | `jvm.threads.live` | 检测线程增长 |
| 线程 | 峰值线程数 | `jvm.threads.peak` | 了解线程峰值 |

### 6.2 强烈推荐指标

| 类别 | 指标 | 建议的 Zabbix key | 监控原因 |
|---|---|---|---|
| 堆 | 堆已提交 | `jvm.heap.committed` | 了解 JVM 堆提交情况 |
| 堆 | Eden 已使用 | `jvm.memory.pool.used[PS_Eden_Space]` | 了解对象分配行为 |
| 堆 | Survivor 已使用 | `jvm.memory.pool.used[PS_Survivor_Space]` | 辅助 GC 诊断 |
| 内存 | 非堆已使用 | `jvm.nonheap.used` | 整体非堆趋势 |
| 内存 | Code Cache 已使用 | `jvm.memory.pool.used[Code_Cache]` | 检测代码缓存压力 |
| 内存 | Compressed Class Space 已使用 | `jvm.memory.pool.used[Compressed_Class_Space]` | 检测类空间增长 |
| GC | 平均 GC 耗时 | `jvm.gc.duration.avg[*]` | 识别开销越来越大的回收 |
| 线程 | 累计启动线程数 | `jvm.threads.started.total` | 检测线程频繁创建销毁；累积值 |
| 线程 | 守护线程数 | `jvm.threads.daemon` | 辅助线程诊断 |
| 运行时 | JVM 启动时间 | `jvm.start.time` | 将重启与故障事件关联 |
| 运行时 | Java 版本 | `jvm.version` | 资产信息与变更检测 |

### 6.3 JBoss 应用服务器指标

JVM 指标能告诉你 Java 进程是否承压，但本身并不能证明 JBoss 应用服务器可以正常处理请求。

对于生产环境的 JBoss EAP 应用，还应考虑以下 JBoss 子系统指标。确切的资源地址和可用属性取决于启用的子系统和 EAP 配置；创建监控项前应先从管理模型中发现它们。

| 类别 | 指标 | 监控原因 | 优先级 |
|---|---|---|---|
| 数据源 | 连接池活动/使用中连接数 | 检测连接需求 | 必需 |
| 数据源 | 连接池可用连接数 | 检测连接池耗尽风险 | 必需 |
| 数据源 | 连接池最大连接数 | 容量参考 | 必需 |
| 数据源 | 超时/被阻塞的连接请求 | 检测连接获取问题 | 必需（如暴露） |
| 数据源 | 连接创建错误 | 检测数据库连接问题 | 推荐 |
| Web / Undertow | 请求数 | 了解请求量 | 推荐 |
| Web / Undertow | 请求处理时间 | 检测请求处理缓慢 | 推荐（如暴露） |
| Web / Undertow | 活动请求数 | 了解并发情况 | 推荐（如暴露） |
| Worker / executor | 繁忙线程数 | 检测工作线程饱和 | 必需（如暴露） |
| Worker / executor | 队列长度 | 检测工作积压 | 必需（如暴露） |
| Worker / executor | 最大线程数 | 容量参考 | 推荐 |
| 部署 | 部署启用/运行状态 | 检测部署失败或停止 | 必需 |
| 部署 | 部署可用性 | 确认应用已部署 | 必需 |
| 事务 | 活动事务数 | 了解事务活动 | 推荐 |
| 事务 | 事务失败/回滚数 | 检测应用或数据库问题 | 推荐 |
| 消息 | 队列深度/消息积压 | 检测消费者滞后 | 条件性（如使用消息） |

**重要区分：** 数据源、Undertow、worker、事务和消息指标属于 JBoss 子系统/应用服务器指标，而不是 JVM Platform MBean 指标。它们仍然通过 JBoss Management API 采集，但来自各自子系统的资源地址。

JVM 可能很健康，而应用却因为数据源连接池耗尽、工作线程饱和、部署失败或下游服务不可用而无法提供服务。

## 7. 推荐的 Zabbix 采集设计

### 7.1 建议采集间隔

| 指标组 | 建议间隔 | 说明 |
|---|---:|---|
| 堆和非堆汇总 | 60 秒 | 常规 JVM 健康 |
| 内存池 | 60 秒 | 包含 Old Gen 和 Metaspace |
| GC 计数器和耗时 | 60 秒 | 计算增量/速率 |
| 线程数 | 60 秒 | 监控趋势 |
| JVM 运行时间 / 启动时间 | 60 秒 | 重启检测 |
| Java 版本 / JVM 参数 | 1 小时或通过发现 | 资产信息，非高频轮询 |
| 部署状态 | 60–300 秒 | 检测应用部署变化 |
| 数据源连接池 | 60 秒 | 对应用可用性很重要 |
| Worker / executor 池 | 60 秒 | 检测饱和 |
| 请求统计 | 60 秒 | 在可用且有用时 |
| 主机 / 进程指标 | 30–60 秒 | 使用现有操作系统模板 |

在支持的情况下，应在一次管理 API 请求中采集多个属性，而不是为每个 Zabbix 监控项单独发起 HTTP 请求。在可行时使用主监控项和依赖监控项解析返回的 JSON。这样可以降低 HTTP 请求开销并简化采集。

### 7.2 建议的 Zabbix 监控项设计

一个实用的设计如下：

1. 为每个逻辑 API 响应创建一个 HTTP agent 主监控项，例如 JVM 内存、运行时、线程和 GC。
2. 使用依赖监控项提取单个 JSON 属性。
3. 使用预处理将字节转换为所需单位，并在合适时计算百分比。
4. 使用计算型监控项或触发器表达式计算速率和增量。
5. 如果模板需要适配不同的 JVM 配置，可对内存池和垃圾回收器使用低级别发现（LLD）。

逻辑结构示例：

```text
JBoss Management API
    |
    +-- JVM memory master item
    |      +-- heap.used
    |      +-- heap.committed
    |      +-- heap.max
    |      +-- nonheap.used
    |
    +-- Memory-pool master item
    |      +-- pool.used[PS_Old_Gen]
    |      +-- pool.used[Metaspace]
    |      +-- pool.used[PS_Eden_Space]
    |
    +-- GC master item
    |      +-- gc.count[PS_Scavenge]
    |      +-- gc.time[PS_Scavenge]
    |      +-- gc.count[PS_MarkSweep]
    |      +-- gc.time[PS_MarkSweep]
    |
    +-- Threading master item
    |      +-- threads.live
    |      +-- threads.peak
    |
    +-- Runtime master item
           +-- uptime
           +-- start-time
```

上述 key 只是建议的命名约定，不是 Zabbix 内置 key。请在模板中将它们实现为 HTTP agent 监控项、依赖监控项、计算型监控项或等价的监控项类型。

### 7.3 可用性与失败处理

监控管理端点本身也很重要。

推荐检查：

- HTTP 请求成功。
- HTTP 响应是合法 JSON。
- Management API 返回成功结果。
- 必需属性存在且为数值。
- 管理端点没有反复超时。
- 认证失败能够与业务故障区分开。

不要将失败的 API 请求转换成指标值 0。采集失败是**未知数据**，而不是堆使用率为 0 或 GC 活动为 0。应为采集失败单独创建触发器。

## 8. 建议告警阈值

这些是初始阈值，并非通用的 JVM 调优规则。在观察正常负载行为和应用 SLO 后再进行调整。

| 指标 | 警告 | 严重 | 说明 |
|---|---|---|---|
| 堆使用率 | > 80% 持续 10 分钟 | > 90% 持续 5 分钟 | 使用 已使用 / 最大值 |
| Old Gen 使用率 | > 75% 持续 10 分钟 | > 90% 持续 5 分钟 | 优先关注持续压力 |
| Metaspace 使用率 | > 75% 持续 10 分钟 | > 90% 持续 5 分钟 | 该 JVM 配置最大值为 256 MB |
| GC 时间占比 | > 5% 持续 10 分钟 | > 10% 持续 10 分钟 | 使用 GC 耗时增量 / 经过时间 |
| Full GC 频率 | 高于正常基线 | 反复 Full GC 且产生影响 | 在观察负载后设定基线 |
| 存活线程数 | 持续增长 | 快速增长 / 接近线程上限 | 避免使用统一的固定阈值 |
| 数据源可用连接数 | 剩余容量低 | 连接池耗尽 / 获取失败 | 结合池大小和负载 |
| Worker 队列长度 | 队列持续增长 | 队列饱和 / 请求失败 | 如暴露 |
| 部署状态 | 非预期状态 | 应用不可用 | 与预期部署匹配 |
| Management API | 间歇性失败 | 持续采集失败 | 区分监控路径故障 |
| JVM 进程 | — | 进程未运行 | 进程级检查 |

### 8.1 告警原则

- 优先使用持续条件而非单次采样，以减少误报。
- 对累积计数器使用趋势、速率和增量指标。
- 在将计数器重置解释为负速率之前，先检测 JVM 重启。
- 尽可能同时针对资源压力和服务影响告警。
- 避免仅凭线程数偏高就告警；应结合线程增长、连接池饱和和请求失败一起判断。
- 将采集失败视为监控问题，而不是健康的零值。
- 根据实际观察到的基线调整阈值，不要原封不动地复制到每个 JBoss 实例。

## 9. `jps` 与 `jcmd`

这些工具的用途不同于持续的 Management API 采集。

| 工具 | 主要用途 | 持续监控 |
|---|---|---|
| `jps` | 发现 Java 进程和 PID | 否 |
| `jcmd` | JVM 诊断和问题排查 | 有限 |
| JBoss Management API | JVM 与 JBoss 应用服务器监控 | 是 |

### 9.1 `jps` — 进程发现

```shell
jps -lv
```

用途：

- 发现 Java 进程。
- 识别 JVM PID。
- 查看启动参数。

它不提供持续的堆、GC 或线程指标。

### 9.2 `jcmd` — JVM 诊断

示例：

```shell
jcmd <PID> VM.version
jcmd <PID> VM.flags
jcmd <PID> GC.heap_info
jcmd <PID> Thread.print
jcmd <PID> GC.class_histogram
```

| 命令 | 信息 |
|---|---|
| `VM.version` | JVM 版本 |
| `VM.flags` | 生效的 JVM 参数 |
| `GC.heap_info` | 堆信息 |
| `Thread.print` | 线程转储 |
| `GC.class_histogram` | 对象/类内存统计 |

`jcmd` 适合问题排查。但是，`Thread.print` 和 `GC.class_histogram` 等命令可能产生大量输出或带来开销。不要每分钟执行它们作为常规监控检查。

## 10. 监控开销与操作安全

### 10.1 哪些操作会消耗资源？

关键在于查询什么以及查询频率。

| 操作 | 预期开销 |
|---|---|
| 读取堆使用量 | 非常低 |
| 读取 Metaspace 使用量 | 非常低 |
| 读取 GC 次数 / 耗时 | 非常低 |
| 读取线程数 | 非常低 |
| 读取 JVM 运行时间 | 非常低 |
| 频繁枚举大量 MBean | 可能较高 |
| 生成线程转储 | 可能较高 |
| 生成类直方图 | 可能较高 |

常规属性读取通常很轻量。但 JBoss Management API 仍需处理 HTTP 请求、认证和管理操作，因此应避免过多轮询和不必要的递归枚举。

## 11. 推荐实施顺序

对于初次生产上线，按以下顺序实施：

### 阶段 1 — JVM 健康基线

- JVM 进程可用性
- JVM 运行时间 / 重启检测
- 堆 已使用 / 最大值 / 使用率
- Old Gen 已使用 / 最大值 / 使用率
- Metaspace 已使用 / 最大值 / 使用率
- Young 和 Full GC 次数 / 耗时
- 存活和峰值线程数
- Management API 可用性

### 阶段 2 — JBoss 应用服务器健康

- 部署状态
- 数据源 活动 / 可用 / 最大连接数
- 数据源连接超时和失败
- Worker / executor 繁忙线程数和队列长度
- 请求数和请求处理时间（如暴露）

## 12. 最终建议

使用 JBoss Management API 作为单一采集路径，采集监控所需的 JVM Platform MBean 属性和 JBoss 子系统指标。

最小可用的生产监控集合为：

1. **可用性：** JVM 进程、管理端点和部署状态。
2. **内存：** 堆、Old Gen 和 Metaspace 的使用量/使用率。
3. **GC：** Young / Full GC 次数、耗时以及派生的 GC 时间占比。
4. **线程：** JVM 存活和峰值线程数，以及 JBoss 工作线程池饱和情况。
5. **数据库连接：** 数据源活动、可用和最大连接数，以及超时数。
6. **应用服务器容量：** Worker 队列 / 繁忙线程数以及请求统计（如暴露）。
7. **主机资源：** CPU、RSS、可用内存、swap、磁盘和网络。

这样可以形成分层视图：

```text
Host
  |
  +-- CPU / memory / disk / network
  |
JVM process
  |
  +-- Heap / Old Gen / Metaspace
  +-- GC
  +-- Threads
  +-- Runtime / uptime
  |
JBoss EAP
  |
  +-- Deployment state
  +-- Datasource pools
  +-- Worker / executor pools
  +-- Web request statistics
  |
Application
  |
  +-- Business health
  +-- Dependency health
  +-- End-to-end availability
```

JVM 健康并不一定意味着应用健康。应结合 JVM 指标、JBoss 子系统指标、主机指标以及应用级健康检查，才能发现整条服务路径上的故障。
