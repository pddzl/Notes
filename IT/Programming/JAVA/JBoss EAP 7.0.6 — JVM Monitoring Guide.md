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

The keys above are suggested naming conventions, not built-in Zabbix keys. Implement them as HTTP agent items, dependent items, calculated items or equivalent item types in your template.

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
