## 1. Objective and Monitoring Approach

This document describes how to monitor a Java application running on JBoss EAP 7.0.6 using the JBoss HTTP Management API.

The collection approach is:

- **JBoss Management API**: the HTTP interface used by the monitoring system.
- **Platform MBean**: the management model that exposes standard JVM MXBean information, such as memory, garbage collection, runtime and threading.
- **Zabbix**: periodically collects the required attributes, calculates rates and utilization, and evaluates triggers.
- **`jps` / `jcmd`**: used for process discovery and troubleshooting, not as the primary continuous monitoring interface.

> **Terminology:** JMX is the Java management technology/API, while MBeans are the managed objects and attributes. JBoss's `platform-mbean` resources expose JVM Platform MXBean information through the JBoss Management Model. In this design, Zabbix reads those attributes through the JBoss HTTP Management API; a separate JMX connector/collection path is not required for the same JVM metrics.

The important point is not that JMX and the JBoss Management API are identical interfaces. They are different access paths to management information. Avoid collecting the same JVM metrics through both paths unless there is a specific requirement.

## 2. Environment Information

| Item | Value |
|---|---|
| Hostname | `czbmessappd01` |
| IP address | `10.162.27.2` |
| OS | Linux EL 8.9 |
| JBoss version | JBoss EAP 7.0.6.GA |
| JDK | Oracle JDK 1.8.0_144 |
| JVM | Java HotSpot 64-Bit Server VM |
| JBoss installation | `/data/app/jboss-eap` |
| Configuration | `standalone-full.xml` |
| Management port | `9990` |
| Management endpoint | `http://10.162.27.2:9990/management` |
| GC algorithm | Parallel / Throughput Collector |

### 2.1 JVM Startup Parameters

```shell
-Xms2048m
-Xmx8192m
-XX:MetaspaceSize=96M
-XX:MaxMetaspaceSize=256m
-Xloggc:/data/app/jboss-eap/standalone/log/gc.log
```

GC log rotation:

- 5 files
- 3 MB per file

## 3. JBoss Management API

JBoss EAP exposes JVM runtime information through its Platform MBean integration.

### 3.1 Authentication

The management endpoint uses HTTP Digest authentication.

```shell
curl --digest -u monitor http://127.0.0.1:9990/management
```

The command prompts for the password.

For production monitoring, use a dedicated read-only monitoring account, protect its credentials, and restrict network access to the management port. Do not expose port `9990` to untrusted networks.

### 3.2 General Query Format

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

Use the relevant `type` address to read the resource you need. Where supported, request related resources together rather than issuing one HTTP request per individual metric.

### 3.3 Available Platform-MBean Resource Types

The following resource types were discovered on this server:

| Resource type | Purpose |
|---|---|
| `buffer-pool` | JVM direct and mapped buffer pools |
| `class-loading` | Loaded and unloaded classes |
| `compilation` | JIT compilation statistics |
| `garbage-collector` | Garbage collection statistics |
| `memory` | Heap and non-heap memory |
| `memory-manager` | Memory manager information |
| `memory-pool` | Eden, Survivor, Old Gen, Metaspace, etc. |
| `operating-system` | JVM-visible operating-system information |
| `runtime` | JVM version, uptime and startup arguments |
| `threading` | JVM thread statistics |

**Important:** These resource types exist in the Platform MBean model, but they are not necessarily child types that can be queried using `read-children-resources` against `core-service=platform-mbean`. Inspect the resource description and use the actual resource address supported by the server.

### 3.4 Inspect Resource Descriptions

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

Because the response is one-line JSON, use `jq` for structured inspection:

```shell
jq . /tmp/platform-mbean.json | grep -Ei \
  'memory-pool|garbage-collector|metaspace|eden|survivor|collection-count|collection-time'
```

## 4. JVM Metrics Available from the Management API

### 4.1 Runtime Information

Resource address:

```json
[
  {"core-service": "platform-mbean"},
  {"type": "runtime"}
]
```

Query:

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

Available information:

| Field | Description | Monitoring priority |
|---|---|---|
| `name` | JVM process name and PID | Recommended |
| `vm-name` | JVM implementation | Inventory |
| `vm-vendor` | JVM vendor | Inventory |
| `vm-version` | JVM version | Inventory |
| `spec-version` | Java specification version | Inventory |
| `uptime` | JVM uptime in milliseconds | **Essential** |
| `start-time` | JVM startup timestamp | **Recommended** |
| `input-arguments` | JVM startup arguments | Diagnostic / inventory |
| `system-properties` | JVM system properties | Diagnostic; avoid collecting sensitive values |

Observed:

- Java HotSpot 64-Bit Server VM
- Oracle Corporation
- Java 1.8.0_144
- Configuration: `standalone-full.xml`
- JVM arguments include `-Xms2048m` and `-Xmx8192m`

For routine monitoring, collect uptime and detect unexpected restarts. Java version and startup arguments are better treated as inventory or change-detection data than high-frequency metrics.

### 4.2 Heap and Non-Heap Memory

Resource address:

```json
[
  {"core-service": "platform-mbean"},
  {"type": "memory"}
]
```

Query:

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

Observed results:

| Metric | Observed value |
|---|---:|
| Heap initial | 2 GiB |
| Heap used | 1.257 GiB |
| Heap committed | 3.348 GiB |
| Heap max | 7.11 GiB |
| Non-heap used | 177.9 MiB |
| Non-heap committed | 193.2 MiB |
| Non-heap max | 1.484 GiB |
| Pending finalization count | 0 |

Heap utilization:

```text
Heap utilization = Heap used / Heap max * 100
                 ≈ 17.68%
```

Heap used / committed:

```text
Heap used / Heap committed * 100
≈ 37.55%
```

**Interpretation:** Heap utilization against maximum is useful for capacity and alerting. Used/committed is also useful as a diagnostic indicator, but committed memory can expand or contract according to JVM behavior. Do not treat it as a substitute for used/max.

Non-heap aggregate maximum is not equivalent to the Metaspace maximum. Monitor Metaspace through its own memory-pool resource.

### 4.3 Threading

Resource address:

```json
[
  {"core-service": "platform-mbean"},
  {"type": "threading"}
]
```

Query:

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

Observed results:

| Metric | Value |
|---|---:|
| Current thread count | 265 |
| Peak thread count | 266 |
| Total started thread count | 380 |
| Daemon thread count | 17 |
| Thread CPU time supported | Yes |
| Thread CPU time enabled | Yes |

A thread count of 265 is not automatically abnormal. Monitor its trend and investigate sustained growth, sudden changes, or proximity to application/server thread limits.

Additional thread metrics worth monitoring, where exposed and useful:

- Current live thread count
- Peak thread count
- Total started thread count (cumulative)
- Daemon thread count
- Deadlocked thread count, if available through the relevant operation
- Application-server worker thread pool active, busy and queue counts (JBoss subsystem metrics; see Section 7)

Thread count alone does not show whether request-processing threads are saturated. For that, monitor JBoss worker and application-specific executor pools as well.

## 5. Memory Pools and Garbage Collection

### 5.1 Memory Pool Results

Query:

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

The server returned these memory pools:

| Memory pool | Type | Used | Maximum | Peak usage |
|---|---|---:|---:|---:|
| `PS_Eden_Space` | Heap | 1.34 GiB | 2.63 GiB | 2.08 GiB |
| `PS_Survivor_Space` | Heap | 90 MB | 90 MB | — |
| `PS_Old_Gen` | Heap | 187 MB | 5.73 GiB | — |
| `Metaspace` | Non-heap | 128 MB | 256 MB | — |
| `Compressed_Class_Space` | Non-heap | 16 MB | 1 GiB | — |
| `Code_Cache` | Non-heap | 45 MB | 240 MB | — |

Assessment of this snapshot:

- **Eden:** A single snapshot is not enough to identify a problem. Watch allocation and Young GC behavior over time.
- **Survivor:** Nearly full in this snapshot, but this alone is not necessarily abnormal.
- **Old Gen:** Current usage is low in this snapshot.
- **Metaspace:** Worth monitoring because its configured maximum is 256 MB.
- **Compressed Class Space:** No immediate concern from this snapshot.
- **Code Cache:** No immediate concern from this snapshot.

Metaspace utilization:

```text
128 MB / 256 MB * 100 = 50%
```

Do not increase `MaxMetaspaceSize` based on a single snapshot. Monitor its growth over time and investigate class loading or classloader leaks if it approaches the limit.

**Monitoring guidance:** For each relevant pool, collect `used`, `committed`, `max` and, where useful, `peak-usage`. Calculate utilization only when `max` is a positive, meaningful value. Some JVM pools report an undefined maximum (`-1` or an equivalent value); do not divide by it or generate a misleading percentage.

For this JVM, prioritize:

1. `PS_Old_Gen` used / max
2. `Metaspace` used / max
3. Eden usage and Young GC activity
4. Survivor usage as supporting diagnostic information
5. Code Cache and Compressed Class Space as lower-priority capacity indicators

### 5.2 Garbage Collector Results

Query:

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

Observed raw result:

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

The JVM uses the Parallel / Throughput Collector, not G1.

| Garbage collector | Type | Collection count | Collection time |
|---|---|---:|---:|
| `PS_Scavenge` | Young GC | 26 | 741 ms |
| `PS_MarkSweep` | Old / Full GC | 1 | 209 ms |

> **Data consistency note:** The earlier notes also contained a different table showing 7 Young GCs / 338 ms and 1 Old GC / 209 ms. That does not match the raw response above (26 / 741 ms). Use the raw response as the source for this snapshot, and verify the values with a fresh query before using them as a baseline.

Assessment:

- Young GC activity appears limited in this snapshot.
- One old-generation collection completed in 209 ms.
- These figures alone do not indicate sustained GC pressure.

GC `collection-count` and `collection-time` are cumulative counters. For monitoring, calculate changes over time rather than treating the raw values as rates.

Recommended derived metrics:

```text
Young GC frequency = increase in Young GC count / elapsed time
Full GC frequency  = increase in Full GC count / elapsed time
GC time ratio      = increase in total GC time / elapsed time * 100
Average GC duration = increase in GC time / increase in GC count
```

Use counter-delta logic that handles JVM restarts and counter resets. Do not calculate an average when the count delta is zero.

## 6. What Should Be Monitored?

Not every exposed attribute needs to become a Zabbix item. The goal is to monitor service health, resource pressure and early signs of degradation without collecting large volumes of low-value data.

### 6.1 Essential JVM Metrics

These should form the baseline JVM template.

| Category | Metric                   | Suggested Zabbix key                | Why monitor it                        |
| -------- | ------------------------ | ----------------------------------- | ------------------------------------- |
| Process  | JVM process availability | `jvm.process.available`             | Detect JVM process exit               |
| Runtime  | JVM uptime               | `jvm.uptime`                        | Detect unexpected restart             |
| Heap     | Heap used                | `jvm.heap.used`                     | Track live heap consumption           |
| Heap     | Heap max                 | `jvm.heap.max`                      | Capacity reference                    |
| Heap     | Heap utilization         | `jvm.heap.pused`                    | Detect heap pressure                  |
| Heap     | Old Gen used             | `jvm.memory.pool.used[PS_Old_Gen]`  | Detect long-lived object accumulation |
| Heap     | Old Gen utilization      | `jvm.memory.pool.pused[PS_Old_Gen]` | Detect Old Gen pressure               |
| Memory   | Metaspace used           | `jvm.memory.pool.used[Metaspace]`   | Detect class metadata growth          |
| Memory   | Metaspace utilization    | `jvm.memory.pool.pused[Metaspace]`  | Detect Metaspace exhaustion risk      |
| GC       | Young GC count           | `jvm.gc.count[PS_Scavenge]`         | Calculate Young GC frequency          |
| GC       | Old / Full GC count      | `jvm.gc.count[PS_MarkSweep]`        | Detect Full GC activity               |
| GC       | GC time                  | `jvm.gc.time[*]`                    | Calculate GC time ratio               |
| Threads  | Live thread count        | `jvm.threads.live`                  | Detect thread growth                  |
| Threads  | Peak thread count        | `jvm.threads.peak`                  | Understand thread peaks               |

### 6.2 Strongly Recommended Metrics

| Category | Metric | Suggested Zabbix key | Why monitor it |
|---|---|---|---|
| Heap | Heap committed | `jvm.heap.committed` | Understand JVM heap commitment |
| Heap | Eden used | `jvm.memory.pool.used[PS_Eden_Space]` | Understand allocation behavior |
| Heap | Survivor used | `jvm.memory.pool.used[PS_Survivor_Space]` | Support GC diagnosis |
| Memory | Non-heap used | `jvm.nonheap.used` | Overall non-heap trend |
| Memory | Code Cache used | `jvm.memory.pool.used[Code_Cache]` | Detect code cache pressure |
| Memory | Compressed Class Space used | `jvm.memory.pool.used[Compressed_Class_Space]` | Detect class-space growth |
| GC | Average GC duration | `jvm.gc.duration.avg[*]` | Identify increasingly expensive collections |
| Threads | Total started threads | `jvm.threads.started.total` | Detect thread churn; cumulative |
| Threads | Daemon thread count | `jvm.threads.daemon` | Supporting thread diagnostics |
| Runtime | JVM start time | `jvm.start.time` | Correlate restarts with incidents |
| Runtime | Java version | `jvm.version` | Inventory and change detection |

### 6.3 JBoss Application-Server Metrics

JVM metrics tell you whether the Java process is under pressure. They do not, by themselves, prove that the JBoss application server can serve requests successfully.

For a production JBoss EAP application, also consider the following JBoss subsystem metrics. Exact resource addresses and available attributes depend on the enabled subsystems and the EAP configuration; discover them from the management model before creating items.

| Category | Metric | Why monitor it | Priority |
|---|---|---|---|
| Datasource | Pool active / in-use connections | Detect connection demand | Essential |
| Datasource | Pool available connections | Detect pool exhaustion risk | Essential |
| Datasource | Pool maximum size | Capacity reference | Essential |
| Datasource | Timed-out / blocked connection requests | Detect connection acquisition problems | Essential, if exposed |
| Datasource | Connection creation errors | Detect database connectivity problems | Recommended |
| Web / Undertow | Request count | Understand request volume | Recommended |
| Web / Undertow | Request processing time | Detect slow request handling | Recommended, if exposed |
| Web / Undertow | Active requests | Understand concurrency | Recommended, if exposed |
| Worker / executor | Busy threads | Detect worker saturation | Essential, if exposed |
| Worker / executor | Queue length | Detect work backlog | Essential, if exposed |
| Worker / executor | Max threads | Capacity reference | Recommended |
| Deployment | Deployment enabled / runtime state | Detect failed or stopped deployment | Essential |
| Deployment | Deployment availability | Confirm application is deployed | Essential |
| Transactions | Active transactions | Understand transaction activity | Recommended |
| Transactions | Transaction failures / rollbacks | Detect application or database issues | Recommended |
| Messaging | Queue depth / message backlog | Detect consumer lag | Conditional, if messaging is used |

**Important distinction:** Datasource, Undertow, worker, transaction and messaging metrics are JBoss subsystem/application-server metrics, not JVM Platform MBean metrics. They are still collected through the JBoss Management API, but from their respective subsystem resource addresses.

A JVM can be healthy while the application is unavailable because the datasource pool is exhausted, worker threads are saturated, a deployment has failed, or a downstream service is unavailable.

## 7. Recommended Zabbix Collection Design

### 7.1 Suggested Collection Intervals

| Metric group | Suggested interval | Notes |
|---|---:|---|
| Heap and non-heap summary | 60 seconds | Routine JVM health |
| Memory pools | 60 seconds | Include Old Gen and Metaspace |
| GC counters and time | 60 seconds | Calculate deltas / rates |
| Thread counts | 60 seconds | Monitor trends |
| JVM uptime / start time | 60 seconds | Restart detection |
| Java version / JVM arguments | 1 hour or discovery | Inventory, not high-frequency polling |
| Deployment status | 60–300 seconds | Detect application deployment changes |
| Datasource pool | 60 seconds | Important for application availability |
| Worker / executor pools | 60 seconds | Detect saturation |
| Request statistics | 60 seconds | If available and useful |
| Host / process metrics | 30–60 seconds | Use the existing OS template |

Collect multiple attributes in one management API request where supported, rather than making a separate HTTP request for every Zabbix item. Parse the returned JSON using a master item and dependent items where practical. This reduces HTTP request overhead and simplifies collection.

### 7.2 Suggested Zabbix Item Design

A practical design is:

1. Create one HTTP agent master item for each logical API response, such as JVM memory, runtime, threading and GC.
2. Use dependent items to extract individual JSON attributes.
3. Use preprocessing to convert bytes to the desired unit and calculate percentages where appropriate.
4. Use calculated items or trigger expressions for rates and deltas.
5. Use low-level discovery for memory pools and garbage collectors if the template must support different JVM configurations.

Example logical structure:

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

The keys above are suggested naming conventions, not built-in Zabbix keys. Implement them as HTTP agent items, dependent items, calculated items or equivalent item types in your template. Section 13 implements this design with a local cron collector that stores the API responses in files on the JBoss host, Zabbix agent items that extract individual metrics from those files, and server-side calculated items for utilization and derived rates — an approach that keeps the management port reachable from localhost only.

### 7.3 Availability and Failure Handling

Monitoring the management endpoint itself is important.

Recommended checks:

- HTTP request succeeds.
- HTTP response is valid JSON.
- Management API returns a successful outcome.
- Required attributes exist and are numeric.
- The management endpoint does not repeatedly time out.
- Authentication failures are distinguishable from application failures.

Do not convert a failed API request into a metric value of zero. A failed collection is **unknown data**, not zero heap usage or zero GC activity. Create a separate trigger for collection failure.

## 8. Suggested Alert Thresholds

These are initial thresholds, not universal JVM tuning rules. Adjust them after observing normal workload behavior and application SLOs.

| Metric | Warning | Critical | Notes |
|---|---|---|---|
| Heap utilization | > 80% for 10 min | > 90% for 5 min | Use used / max |
| Old Gen utilization | > 75% for 10 min | > 90% for 5 min | Prefer sustained pressure |
| Metaspace utilization | > 75% for 10 min | > 90% for 5 min | This JVM has a 256 MB configured maximum |
| GC time ratio | > 5% for 10 min | > 10% for 10 min | Use GC-time delta / elapsed time |
| Full GC frequency | Higher than normal baseline | Repeated Full GCs with impact | Set baseline after observing workload |
| Live thread count | Sustained growth | Rapid growth / near thread limit | Avoid a universal fixed threshold |
| Datasource available connections | Low remaining capacity | Pool exhausted / acquisition failures | Use pool size and workload |
| Worker queue length | Sustained queue growth | Queue saturation / request failures | If exposed |
| Deployment state | Not in expected state | Application unavailable | Match expected deployment |
| Management API | Intermittent failure | Sustained collection failure | Distinguish monitoring-path failure |
| JVM process | — | Process not running | Process-level check |

### 8.1 Alerting Principles

- Prefer sustained conditions over a single sample to reduce false positives.
- Use trend, rate and delta metrics for cumulative counters.
- Detect JVM restarts before interpreting counter resets as negative rates.
- Alert on both resource pressure and service impact where possible.
- Avoid alerting on a high thread count alone; use thread growth, pool saturation and request failures together.
- Treat collection failure as a monitoring problem, not as a healthy zero value.
- Tune thresholds from observed baselines rather than copying them unchanged to every JBoss instance.

## 9. `jps` and `jcmd`

These tools serve different purposes from continuous management-API collection.

| Tool | Primary purpose | Continuous monitoring |
|---|---|---|
| `jps` | Discover Java processes and PIDs | No |
| `jcmd` | JVM diagnostics and troubleshooting | Limited |
| JBoss Management API | JVM and JBoss application-server monitoring | Yes |

### 9.1 `jps` — Process Discovery

```shell
jps -lv
```

Useful for:

- Discovering Java processes.
- Identifying JVM PIDs.
- Inspecting startup arguments.

It does not provide continuous heap, GC or thread metrics.

### 9.2 `jcmd` — JVM Diagnostics

Examples:

```shell
jcmd <PID> VM.version
jcmd <PID> VM.flags
jcmd <PID> GC.heap_info
jcmd <PID> Thread.print
jcmd <PID> GC.class_histogram
```

| Command | Information |
|---|---|
| `VM.version` | JVM version |
| `VM.flags` | Effective JVM flags |
| `GC.heap_info` | Heap information |
| `Thread.print` | Thread dump |
| `GC.class_histogram` | Object / class memory statistics |

`jcmd` is useful for troubleshooting. However, commands such as `Thread.print` and `GC.class_histogram` can produce large outputs or incur overhead. Do not execute them every minute as routine monitoring checks.

## 10. Monitoring Overhead and Operational Security

### 10.1 What Consumes Resources?

The important factors are what you query and how frequently you query it.

| Operation | Expected overhead |
|---|---|
| Read heap usage | Very low |
| Read Metaspace usage | Very low |
| Read GC count / time | Very low |
| Read thread count | Very low |
| Read JVM uptime | Very low |
| Enumerate many MBeans frequently | Potentially higher |
| Generate thread dump | Potentially significant |
| Generate class histogram | Potentially significant |

Ordinary attribute reads are generally lightweight. The JBoss Management API still processes HTTP requests, authentication and management operations, so avoid excessive polling and unnecessary recursive enumeration.

## 11. Recommended Implementation Priority

For an initial production rollout, implement in this order:

### Phase 1 — JVM Health Baseline

- JVM process availability
- JVM uptime / restart detection
- Heap used / max / utilization
- Old Gen used / max / utilization
- Metaspace used / max / utilization
- Young and Full GC count / time
- Live and peak thread counts
- Management API availability

### Phase 2 — JBoss Application-Server Health

- Deployment state
- Datasource active / available / max connections
- Datasource connection timeouts and failures
- Worker / executor busy threads and queue length
- Request count and processing time, where exposed

## 12. Final Recommendation

Use the JBoss Management API as the single collection path for JVM Platform MBean attributes and the JBoss subsystem metrics required by monitoring.

The minimum useful production monitoring set is:

1. **Availability:** JVM process, management endpoint and deployment state.
2. **Memory:** Heap, Old Gen and Metaspace usage/utilization.
3. **GC:** Young / Full GC count, time and derived GC time ratio.
4. **Threads:** Live and peak JVM threads, plus JBoss worker-pool saturation.
5. **Database connectivity:** Datasource active, available and maximum connections, plus timeouts.
6. **Application-server capacity:** Worker queue / busy threads and request statistics where exposed.
7. **Host resources:** CPU, RSS, available memory, swap, disk and network.

This gives a layered view:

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

A healthy JVM does not necessarily mean a healthy application. Combine JVM metrics with JBoss subsystem metrics, host metrics and an application-level health check to detect failures across the full service path.

## 13. Zabbix Implementation (JVM: Heap, Memory, GC, Threads)

This section turns the design from Section 7 into a concrete Zabbix 7.0 LTS configuration, limited to JVM metrics: heap and non-heap memory, memory pools, garbage collection, threads, and JVM uptime (needed for restart detection and GC counter-reset handling). JBoss subsystem metrics (Section 6.3) are out of scope here.

**Collection model (three layers):**

1. **Local collector** — a cron job on the JBoss host fetches all five platform-mbean resources in a **single composite request** once per minute with `curl` against `http://127.0.0.1:9990/management` and stores the combined JSON in a local file.
2. **Zabbix agent** — one Zabbix agent item per metric (`jvm.heap.used`, `jvm.heap.max`, ...) extracts a single value from that local file with `jq`. Polling never touches the management API.
3. **Zabbix server** — calculates utilization (`used / max`), GC frequency and GC time ratio from the collected values (calculated items), and evaluates triggers.

**Resource cost:** the management API is called exactly **once** per minute by the collector (one composite request = one Digest handshake), regardless of how many metrics Zabbix polls — each poll is a local file read. Never let a Zabbix item call `curl` itself; that multiplies API requests by the number of items.

### 13.1 Prerequisites and Macros

Requirements:

- Zabbix agent installed and running on the JBoss host, with `curl` and `jq` available.
- The management endpoint reachable on `127.0.0.1:9990` from the JBoss host itself (verified with the curl commands from Section 3.2).
- A dedicated read-only JBoss management user (`monitor`), per Section 3.1.
- A Zabbix agent interface on the JBoss host in Zabbix.
- A cache directory `/var/lib/zabbix/jboss_cache/` owned by the `zabbix` user (Section 13.2).

Create the following user macros on the host (or on the template):

| Macro                             | Example value | Purpose                                      |
| --------------------------------- | ------------- | -------------------------------------------- |
| `{$JVM.HEAP.PUSED.MAX.WARN}`      | `80`          | Heap utilization warning threshold, %        |
| `{$JVM.HEAP.PUSED.MAX.CRIT}`      | `90`          | Heap utilization critical threshold, %       |
| `{$JVM.OLDGEN.PUSED.MAX.WARN}`    | `75`          | Old Gen utilization warning threshold, %     |
| `{$JVM.OLDGEN.PUSED.MAX.CRIT}`    | `90`          | Old Gen utilization critical threshold, %    |
| `{$JVM.METASPACE.PUSED.MAX.WARN}` | `75`          | Metaspace utilization warning threshold, %   |
| `{$JVM.METASPACE.PUSED.MAX.CRIT}` | `90`          | Metaspace utilization critical threshold, %  |
| `{$JVM.GC.TIME.RATIO.WARN}`       | `5`           | GC time ratio warning threshold, %           |
| `{$JVM.GC.TIME.RATIO.CRIT}`       | `10`          | GC time ratio critical threshold, %          |
| `{$JVM.FULLGC.PER.HOUR}`          | `3`           | Full GC count within 1h considered abnormal  |
| `{$JVM.THREADS.GROWTH.RATIO}`     | `1.2`         | Live-thread growth ratio (15m avg vs 1h avg) |

The endpoint URL and Digest credentials no longer live in Zabbix; they live in the host-side configuration files in Section 13.2. Keep those files owned by the `zabbix` user with `0600` permissions (Section 3.1).

### 13.2 Local Collection and Storage

A cron job on the JBoss host fetches all five resources in one `composite` request once per minute and stores the combined response locally. Zabbix items then read only this file.

Credentials file `/etc/zabbix/jboss_monitor.conf` (owned by `zabbix`, mode `0600`):

```shell
JB_URL="http://127.0.0.1:9990/management"
JB_USER="monitor"
JB_PASS="<secret>"
```

Collector script `/etc/zabbix/scripts/jboss_collect.sh` (owned by `zabbix`, mode `0700`):

`mkdir -p /var/lib/zabbix/jboss_cache`

```shell
#!/bin/sh
# Fetches all five platform-mbean resources in one composite request.
set -eu
CACHE=/var/lib/zabbix/jboss_cache
. /etc/zabbix/jboss_monitor.conf

curl --digest -sS -m 1 -f \
  -u "$JB_USER:$JB_PASS" \
  -H 'Content-Type: application/json' \
  -d '{
    "operation": "composite",
    "address": [],
    "steps": [
      {"operation": "read-resource", "address": [{"core-service": "platform-mbean"}, {"type": "memory"}], "include-runtime": true},
      {"operation": "read-resource", "address": [{"core-service": "platform-mbean"}, {"type": "memory-pool"}], "recursive": true, "include-runtime": true},
      {"operation": "read-resource", "address": [{"core-service": "platform-mbean"}, {"type": "garbage-collector"}], "recursive": true, "include-runtime": true},
      {"operation": "read-resource", "address": [{"core-service": "platform-mbean"}, {"type": "threading"}], "include-runtime": true},
      {"operation": "read-resource", "address": [{"core-service": "platform-mbean"}, {"type": "runtime"}], "include-runtime": true}
    ]
  }' \
  "$JB_URL" > "$CACHE/platform-mbean.tmp"

grep -q success "$CACHE/platform-mbean.tmp"
mv "$CACHE/platform-mbean.tmp" "$CACHE/platform-mbean.json"
```

Design details:

- The `composite` operation executes all five reads in **one** HTTP request: one Digest handshake, one management-API call per minute.
- A composite is atomic: if any step fails, the whole response reports a failed outcome and is never published — the single `grep -q success` check covers all five resources.
- `curl -m 1` caps the fetch at one second — sufficient for a localhost composite, but if the JVM is heavily loaded the request may occasionally miss it, leaving the cache stale until the next minute. If the collection-freshness trigger (Section 13.9) fires sporadically, raise the limit before investigating anything else.
- `curl -f` plus the sanity check means a failed or malformed response never reaches the cache; the previous file stays in place.
- The write is atomic (`mv` over a `.tmp` name), so Zabbix never reads a half-written file.
- `timestamp` is refreshed only after the fetch succeeds. It is what the freshness trigger in Section 13.9 watches — if collection fails, the agent items keep returning the last stored values and `nodata()` would never fire, so this timestamp item is essential.
- Any failure aborts the script (`set -e`), leaving the timestamp stale.

Step order inside the composite (fixed — the jq paths in Sections 13.3–13.7 depend on it):

| Step              | Resource                | Source      |
| ----------------- | ----------------------- | ----------- |
| `result."step-1"` | Heap / non-heap summary | Section 4.2 |
| `result."step-2"` | All memory pools        | Section 5.1 |
| `result."step-3"` | GC counters             | Section 5.2 |
| `result."step-4"` | Thread counters         | Section 4.3 |
| `result."step-5"` | uptime                  | Section 4.1 |

Cache contents:

| File                  | Content                                           |
| --------------------- | ------------------------------------------------- |
| `platform-mbean.json` | Combined composite response (`step-1` … `step-5`) |

Cron scheduling (one-minute granularity matches the 60s item intervals). The `zabbix` user field is valid **only** in the system crontab files (`/etc/crontab`, `/etc/cron.d/*`) — putting it in a user crontab (e.g. root's `crontab -e`) makes cron try to execute `zabbix` as a command, which fails with `zabbix: command not found`.

Preferred — a dedicated file in `/etc/cron.d/` (user field allowed):

```text
# /etc/cron.d/jboss_monitor
* * * * * zabbix /etc/zabbix/scripts/jboss_collect.sh > /dev/null 2>&1
```

Alternative — a zabbix user crontab (no user field; create it from root with `crontab -u zabbix -e`):

```text
* * * * * /etc/zabbix/scripts/jboss_collect.sh > /dev/null 2>&1
```

Test manually before creating items:

```shell
/etc/zabbix/scripts/jboss_collect.sh
jq . /var/lib/zabbix/jboss_cache/platform-mbean.json | head -40
jq -r '.result."step-1".result."heap-memory-usage".used' /var/lib/zabbix/jboss_cache/platform-mbean.json
jq -r '.result."step-3".result.name."PS_Scavenge"."collection-count"' /var/lib/zabbix/jboss_cache/platform-mbean.json
cat /var/lib/zabbix/jboss_cache/timestamp
```

> **Note:** `step-5` (runtime) is collected only to provide `uptime` for restart and counter-reset logic. Other runtime attributes are inventory data (Section 4.1) and should not be polled at 60s. Because cron runs on the minute and Zabbix polls asynchronously, each metric can be up to ~60s behind real time; that is acceptable at a 60s interval. If you remove or reorder steps, update the jq paths in Sections 13.3–13.7 accordingly.

### 13.3 Heap and Non-Heap Items

Zabbix agent items extract each value from the cached `platform-mbean.json` (`step-1` of the composite) with `jq` — polling never touches the management API. Add the lines to `/etc/zabbix/zabbix_agentd.d/jboss.conf` (and restart the agent once after all UserParameters from Sections 13.3–13.7 are in place):

```shell
UserParameter=jvm.heap.used,jq -r '.result."step-1".result."heap-memory-usage".used' /var/lib/zabbix/jboss_cache/platform-mbean.json
UserParameter=jvm.heap.committed,jq -r '.result."step-1".result."heap-memory-usage".committed' /var/lib/zabbix/jboss_cache/platform-mbean.json
UserParameter=jvm.heap.max,jq -r '.result."step-1".result."heap-memory-usage".max' /var/lib/zabbix/jboss_cache/platform-mbean.json
UserParameter=jvm.nonheap.used,jq -r '.result."step-1".result."non-heap-memory-usage".used' /var/lib/zabbix/jboss_cache/platform-mbean.json
UserParameter=jvm.memory.finalizing.pending,jq -r '.result."step-1".result."pending-finalization-count"' /var/lib/zabbix/jboss_cache/platform-mbean.json
```

Item configuration (all five): type `Zabbix agent`, interval 60s, Type of information `Numeric (unsigned)`.

| Name | Key | Units |
|---|---|---|
| JVM heap used | `jvm.heap.used` | B |
| JVM heap committed | `jvm.heap.committed` | B |
| JVM heap max | `jvm.heap.max` | B |
| JVM non-heap used | `jvm.nonheap.used` | B |
| JVM pending finalization count | `jvm.memory.finalizing.pending` | — |

`jvm.memory.finalizing.pending` is normally `0` — this is the healthy state, not an outage (verified live on `czbmessappd01`). It only becomes meaningful if it stays above `0` and grows, which points to a Finalizer-queue backlog in the application. Treat it as a diagnostic item with history only; no alert.

Heap utilization `jvm.heap.pused` (used/max) is calculated on the Zabbix server — see Section 13.8.

### 13.4 Memory Pool Items

The pool names on this JVM are `PS_Eden_Space`, `PS_Survivor_Space`, `PS_Old_Gen`, `Metaspace`, `Compressed_Class_Space` and `Code_Cache` (Section 5.1). A parameterized UserParameter extracts `used` and `max` from `step-2` of the composite — note the pools are keyed under `result.name`, exactly like the garbage-collector response (Section 5.2), which was confirmed against the live server:

```shell
UserParameter=jvm.memory.pool.used[*],jq -r --arg p "$1" '.result."step-2".result.name[$p].usage.used' /var/lib/zabbix/jboss_cache/platform-mbean.json
UserParameter=jvm.memory.pool.max[*],jq -r --arg p "$1" '.result."step-2".result.name[$p].usage.max' /var/lib/zabbix/jboss_cache/platform-mbean.json
```

Items, in the priority order of Section 5.1 (type `Zabbix agent`, 60s, `Numeric (unsigned)`):

| Name | Key | Units | Priority |
|---|---|---|---|
| JVM Old Gen used | `jvm.memory.pool.used[PS_Old_Gen]` | B | Essential |
| JVM Old Gen max | `jvm.memory.pool.max[PS_Old_Gen]` | B | Essential |
| JVM Metaspace used | `jvm.memory.pool.used[Metaspace]` | B | Essential |
| JVM Metaspace max | `jvm.memory.pool.max[Metaspace]` | B | Essential |
| JVM Eden used | `jvm.memory.pool.used[PS_Eden_Space]` | B | Recommended |
| JVM Survivor used | `jvm.memory.pool.used[PS_Survivor_Space]` | B | Recommended |
| JVM Code Cache used | `jvm.memory.pool.used[Code_Cache]` | B | Lower |
| JVM Compressed Class Space used | `jvm.memory.pool.used[Compressed_Class_Space]` | B | Lower |

Utilization for Old Gen and Metaspace (used/max) is calculated on the Zabbix server — see Section 13.8. Only create utilization items for pools whose maximum is defined (Section 5.1). All six pools on this JVM report a defined maximum, but verify once with `jq '.result."step-2"' /var/lib/zabbix/jboss_cache/platform-mbean.json` before dividing; a pool reporting `-1` must not get a utilization item.

**Important:** all five step paths have been verified against the live server (`czbmessappd01`): `step-1` (memory) and `step-4` (threading) attributes sit directly under the step result; `step-2` (memory-pool) pools and `step-3` (garbage-collector) entries are keyed under `result.name` in the underscore form (`PS_Old_Gen`, `PS_Scavenge`, ...) with `usage`/`peak-usage` composite objects. If you replicate this on another server, re-check the nesting with `jq '.result."step-2"' /var/lib/zabbix/jboss_cache/platform-mbean.json` before trusting the jq paths.

If the template must support several JVMs with different pool names, convert these static items into an LLD rule that discovers `{#POOL.NAME}` from `step-2` of the composite. For this fixed JVM, static items are simpler and were chosen deliberately (Section 7.2).

### 13.5 GC Items

The jq paths below read `step-3` of the composite; the underlying resource shape is the raw response in Section 5.2:

```shell
UserParameter=jvm.gc.count[*],jq -r --arg c "$1" '.result."step-3".result.name[$c]."collection-count"' /var/lib/zabbix/jboss_cache/platform-mbean.json
UserParameter=jvm.gc.time[*],jq -r --arg c "$1" '.result."step-3".result.name[$c]."collection-time"' /var/lib/zabbix/jboss_cache/platform-mbean.json
```

| Name | Key | Units |
|---|---|---|
| JVM Young GC count | `jvm.gc.count[PS_Scavenge]` | — |
| JVM Young GC time | `jvm.gc.time[PS_Scavenge]` | ms |
| JVM Full GC count | `jvm.gc.count[PS_MarkSweep]` | — |
| JVM Full GC time | `jvm.gc.time[PS_MarkSweep]` | ms |

All four are **cumulative counters** (Section 5.2); never alert on their absolute values. The derived metrics (frequency, time ratio, average duration) are calculated on the Zabbix server — see Section 13.8.

### 13.6 Thread Items

```text
UserParameter=jvm.threads.live,jq -r '.result."step-4".result."thread-count"' /var/lib/zabbix/jboss_cache/platform-mbean.json
UserParameter=jvm.threads.peak,jq -r '.result."step-4".result."peak-thread-count"' /var/lib/zabbix/jboss_cache/platform-mbean.json
UserParameter=jvm.threads.started.total,jq -r '.result."step-4".result."total-started-thread-count"' /var/lib/zabbix/jboss_cache/platform-mbean.json
UserParameter=jvm.threads.daemon,jq -r '.result."step-4".result."daemon-thread-count"' /var/lib/zabbix/jboss_cache/platform-mbean.json
```

| Name | Key | Units |
|---|---|---|
| JVM live threads | `jvm.threads.live` | — |
| JVM peak threads | `jvm.threads.peak` | — |
| JVM total started threads | `jvm.threads.started.total` | — |
| JVM daemon threads | `jvm.threads.daemon` | — |

`jvm.threads.started.total` is cumulative; use it for churn analysis, not absolute alerting (Section 4.3). Thread counts alone do not prove request-thread saturation; that requires JBoss worker-pool metrics, which are out of scope here (Section 4.3, Section 6.3).

### 13.7 Uptime and Collection-Timestamp Items

```text
UserParameter=jvm.uptime,jq -r '.result."step-5".result.uptime' /var/lib/zabbix/jboss_cache/platform-mbean.json
```

| Name                          | Key                       | Preprocessing             | Units    |
| ----------------------------- | ------------------------- | ------------------------- | -------- |
| JVM uptime                    | `jvm.uptime`              | Custom multiplier `0.001` | uptime   |

The multiplier converts milliseconds to seconds so Zabbix renders "1d 2h" style values (Section 4.1). `jboss.collect.timestamp` is the freshness sentinel used by the trigger in Section 13.9: if the collector dies, the metric items keep returning the last cached values and look healthy, so only the timestamp proves the data is current.

### 13.8 Server-Side Calculated Items

All ratios and rates are calculated on the Zabbix server (type: Calculated, interval: 60s; `//` refers to the current host and works inside templates):

| Name                           | Key                                       | Formula                                                                                                                                                                  | Units |
| ------------------------------ | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----- |
| JVM heap utilization           | `jvm.heap.utilization`                    | `last(//jvm.heap.used) / last(//jvm.heap.max) * 100`                                                                                                                     | %     |
| JVM Old Gen utilization        | `jvm.memory.pool.utilization[PS_Old_Gen]` | `last(//jvm.memory.pool.used[PS_Old_Gen]) / last(//jvm.memory.pool.max[PS_Old_Gen]) * 100`                                                                               | %     |
| JVM Metaspace utilization      | `jvm.memory.pool.utilization[Metaspace]`  | `last(//jvm.memory.pool.used[Metaspace]) / last(//jvm.memory.pool.max[Metaspace]) * 100`                                                                                 | %     |
| JVM Young GC frequency         | `jvm.gc.young.freq`                       | `change(//jvm.gc.count[PS_Scavenge])`                                                                                                                                    | —     |
| JVM Full GC frequency          | `jvm.gc.full.freq`                        | `change(//jvm.gc.count[PS_MarkSweep])`                                                                                                                                   | —     |
| JVM GC time ratio (5m)         | `jvm.gc.time.ratio`                       | `(last(//jvm.gc.time[PS_Scavenge]) + last(//jvm.gc.time[PS_MarkSweep]) - min(//jvm.gc.time[PS_Scavenge],5m) - min(//jvm.gc.time[PS_MarkSweep],5m)) / (300 * 1000) * 100` | %     |
| JVM Young GC avg duration (5m) | `jvm.gc.duration.avg[PS_Scavenge]`        | `(last(//jvm.gc.time[PS_Scavenge]) - min(//jvm.gc.time[PS_Scavenge],5m)) / (last(//jvm.gc.count[PS_Scavenge]) - min(//jvm.gc.count[PS_Scavenge],5m))`                    | ms    |

Notes:

- The utilization formulas divide by `max`; create a utilization item only for pools with a defined maximum (Section 5.1). If a maximum is undefined, the calculated item turns unsupported rather than reporting a fake percentage — that is the desired behavior.
- With a 60s interval, `change(...)` is "per minute".
- `jvm.gc.duration.avg[PS_Scavenge]` divides by the count delta; when no Young GC happened in the window the delta is 0 and the expression fails. Configure the item's **Custom on error** to discard such values and read the gaps as "no GC in window" (Section 5.2).
- Counter resets after a JVM restart produce negative deltas; they never satisfy `> 0` conditions, and the restart trigger in Section 13.9 explains the event.
- **Window-delta idiom:** do not use time-shifted `last()` (`last(//key,#1,5m)` fails item validation with "invalid number of parameters in function last"; the colon form `#1:5m` is also rejected by the expression parser). For a monotonic counter, `last(//key) - min(//key,5m)` gives the increase over the last 5 minutes and is restart-safe: after a counter reset the window contains both the old high value and the new low one, so `min` keeps the delta small and non-negative.

### 13.9 Triggers

Expressions use host-less `//` references, which resolve to the current host (or template host). Thresholds come from Section 8 and are initial values.

**Prerequisite:** a trigger can only reference items that already exist on that host — create the agent items (Sections 13.3–13.7) and the calculated items (Section 13.8) before the triggers. Referencing a wrong or not-yet-created key (e.g. a renamed `jvm.heap.utilization` instead of `jvm.heap.pused`) fails validation with "error expression starting from".

**Collection freshness** (severity Warning) — implements "unknown data, not zero" from Section 7.3. It fires when the local collector has not completed a full fetch within the last 3 minutes (cron dead, wrong password, JBoss management API down):

```text
fuzzytime(//jboss.collect.timestamp,180)=0
```

> **Why not `nodata()`:** if the collector dies, the agent items keep returning the last cached values, so `nodata()` on the metric items never fires. Only the timestamp item proves the data is current.

**Restart and utilization triggers:**

| Name                                  | Severity | Expression                                                                                          |
| ------------------------------------- | -------- | --------------------------------------------------------------------------------------------------- |
| JBoss JVM restarted                   | Average  | `last(//jvm.uptime)<60`                                                                             |
| Heap utilization high (warning)       | Warning  | `min(//jvm.heap.pused,10m)>{$JVM.HEAP.PUSED.MAX.WARN}`                                              |
| Heap utilization high (critical)      | High     | `min(//jvm.heap.pused,5m)>{$JVM.HEAP.PUSED.MAX.CRIT}`                                               |
| Old Gen utilization high (warning)    | Warning  | `min(//jvm.memory.pool.pused[PS_Old_Gen],10m)>{$JVM.OLDGEN.PUSED.MAX.WARN}`                         |
| Old Gen utilization high (critical)   | High     | `min(//jvm.memory.pool.pused[PS_Old_Gen],5m)>{$JVM.OLDGEN.PUSED.MAX.CRIT}`                          |
| Metaspace utilization high (warning)  | Warning  | `min(//jvm.memory.pool.pused[Metaspace],10m)>{$JVM.METASPACE.PUSED.MAX.WARN}`                       |
| Metaspace utilization high (critical) | High     | `min(//jvm.memory.pool.pused[Metaspace],5m)>{$JVM.METASPACE.PUSED.MAX.CRIT}`                        |
| GC time ratio high (warning)          | Warning  | `min(//jvm.gc.time.ratio,10m)>{$JVM.GC.TIME.RATIO.WARN}`                                            |
| GC time ratio high (critical)         | High     | `min(//jvm.gc.time.ratio,10m)>{$JVM.GC.TIME.RATIO.CRIT}`                                            |
| Full GC count abnormal (1h)           | Average  | `last(//jvm.gc.count[PS_MarkSweep]) - min(//jvm.gc.count[PS_MarkSweep],1h)>={$JVM.FULLGC.PER.HOUR}` |
| Live thread count growing             | Warning  | `avg(//jvm.threads.live,15m) > avg(//jvm.threads.live,1h) * {$JVM.THREADS.GROWTH.RATIO}`            |

Alerting principles from Section 8.1 apply: sustained conditions over single samples, and a thread-growth alarm is a prompt to investigate, not a fixed limit. JVM *process* availability (`jvm.process.available`) is a host/agent-level check outside this management-API scope (Section 6.1).

### 13.10 Validation Checklist

1. Run the collector manually: `platform-mbean.json` exists in `/var/lib/zabbix/jboss_cache/`, contains `"outcome": "success"` with all five steps, and `timestamp` is current.
2. `zabbix_agentd -t jvm.heap.used` (and the other keys) returns numbers after the agent restart; every item shows fresh data within one interval.
3. Verify the composite nesting and jq paths against the cache itself: `jq . /var/lib/zabbix/jboss_cache/platform-mbean.json`. All paths were verified live on `czbmessappd01` (see the Important note in Section 13.4); re-check them if you replicate this on another server or JBoss/JDK version.
4. Failure semantics: temporarily set a wrong password in `/etc/zabbix/jboss_monitor.conf`. Within ~3 minutes the collection-freshness trigger must fire; the metric items must NOT report zeros — they keep serving the last cached values, which is exactly why the timestamp trigger exists (Section 7.3). Restore the password afterwards.
5. Restart handling: bounce a test JVM and confirm the restart trigger fires and recovers, and that GC counter resets produce no false GC alarms.
6. Let the counters run for a few days, then tune the threshold macros to the observed baseline (Section 8.1).

Implementation summary: 1 local collector (cron, one composite management-API request per minute), 23 Zabbix agent items extracting metrics from the local cache, 7 server-side calculated items and 12 triggers — covering exactly the JVM heap, memory pools, GC, threads and uptime described in Sections 4 and 5.
