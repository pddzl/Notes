> **Version:** Zabbix 7.0 LTS  
> **Category:** Monitoring / Infrastructure / SRE  
> **Scope:** Architecture, components, processes, communication, data flow, HA, performance and troubleshooting.

## 1. Overview

`Zabbix` is an enterprise-grade open-source monitoring platform used to monitor:

- Linux and Windows servers
- Network devices (switches, routers, firewalls)
- Virtualization platforms (VMware, Hyper-V)
- Databases (MySQL, PostgreSQL, Oracle)
- Middleware and applications
- Web services and APIs
- Cloud infrastructure
- Business services and application availability

`Zabbix` uses a centralized monitoring architecture. Its core components are:

1. `Zabbix Server` – Central monitoring and event-processing engine.
2. `Zabbix Proxy` – Distributed data collection and buffering.
3. `Zabbix Agent` – Collects metrics from monitored hosts.
4. `Zabbix Agent 2` – Extensible agent with a plugin architecture.
5. `Database` – Stores configuration, history, trends and events.
6. `Web Frontend` – Provides the management interface and visualization.
7. `Zabbix Web Service` – Generates scheduled PDF reports.

### 1.1 Overall architecture

```mermaid
flowchart TB
    WEB["Web Frontend<br/>Nginx / Apache + PHP"]
    SERVER["Zabbix Server<br/>Monitoring & Event Engine"]
    DB[("Zabbix Database<br/>MySQL / PostgreSQL")]
    PROXY1["Zabbix Proxy 1"]
    PROXY2["Zabbix Proxy 2"]
    AGENT1["Zabbix Agent / Agent 2"]
    AGENT2["Zabbix Agent / Agent 2"]
    SNMP["SNMP Devices"]
    IPMI["IPMI Devices"]
    API["External APIs / Services"]

    WEB <--> DB
    SERVER <--> DB
    WEB <-->|API / Requests| SERVER

    SERVER <--> PROXY1
    SERVER <--> PROXY2

    PROXY1 <--> AGENT1
    PROXY1 <--> SNMP
    PROXY2 <--> AGENT2
    PROXY2 <--> IPMI

    SERVER --> API
```

The main architecture follows this principle:

- Agents and proxies collect monitoring data.
- The Zabbix Server processes monitoring data and evaluates triggers.
- The database stores monitoring and configuration information.
- The frontend provides access to monitoring information.
- Notification mechanisms deliver alerts to administrators.

Official documentation: [https://www.zabbix.com/documentation/7.0/en/manual/introduction](https://www.zabbix.com/documentation/7.0/en/manual/introduction)

## 2. Core Components

### 2.1 Zabbix Server

**Zabbix Server is the central component of the entire monitoring platform.**

It is responsible for:

|Function|Description|
|---|---|
|Data collection|Polls monitored devices and receives incoming data|
|Data processing|Processes incoming monitoring values|
|Trigger evaluation|Evaluates trigger expressions and detects problems|
|Event processing|Generates and processes monitoring events|
|Alert management|Executes actions when problems occur|
|Notification|Sends email, SMS, webhooks and other notifications|
|Proxy management|Communicates with proxies and synchronizes configurations|
|Configuration management|Maintains monitoring configuration in memory|
|Internal monitoring|Monitors its own processes and performance|

#### Main Server processing components

|Process|Responsibility|
|---|---|
|`poller`|Executes passive monitoring checks|
|`agent poller`|Handles asynchronous agent checks|
|`unreachable poller`|Checks unavailable hosts and interfaces|
|`icmp pinger`|Performs ICMP checks|
|`snmp poller`|Performs SNMP monitoring|
|`ipmi poller`|Performs IPMI checks|
|`java poller`|Collects Java application metrics|
|`odbc poller`|Executes ODBC monitoring checks|
|`http poller`|Performs web monitoring checks|
|`browser poller`|Executes browser-based checks|
|`trapper`|Receives incoming data and proxy communication|
|`preprocessing manager`|Manages preprocessing tasks|
|`preprocessing worker`|Processes incoming monitoring values|
|`history syncer`|Writes historical data to the database|
|`configuration syncer`|Maintains configuration cache|
|`housekeeper`|Removes expired monitoring data|
|`alerter`|Sends notifications|
|`escalator`|Processes action escalations|
|`timer`|Handles scheduled operations|
|`discovery manager`|Manages network discovery|
|`discovery worker`|Executes network discovery|
|`proxy poller`|Communicates with passive proxies|
|`availability manager`|Manages host availability information|

**Important:** The actual process types and process counts depend on configuration, enabled features and Zabbix version.

### 2.2 Zabbix Proxy

Zabbix Proxy is an optional component that collects monitoring data on behalf of Zabbix Server.

It is particularly useful in:

- Distributed enterprise environments
- Remote offices and branches
- Different network segments
- Data centers with restricted connectivity
- Large-scale monitoring environments

#### Main responsibilities

|Function|Description|
|---|---|
|Data collection|Collects metrics from monitored devices|
|Local buffering|Temporarily stores collected data|
|Preprocessing|Performs configured preprocessing|
|Configuration synchronization|Receives monitoring configuration from Server|
|Data transmission|Sends collected data to Server|
|Availability monitoring|Tracks monitored host availability|
|Network discovery|Performs configured discovery tasks|

#### Proxy architecture

```mermaid
flowchart TB
    SERVER["Zabbix Server"]
    DB[("Central Database")]
    PROXY["Zabbix Proxy"]
    PDB[("Proxy Local Database / Buffer")]
    A1["Linux Agent"]
    A2["Windows Agent"]
    SNMP["Network Devices"]
    VM["VMware"]

    SERVER <--> DB
    SERVER <-->|Configuration / Monitoring Data| PROXY
    PROXY <--> PDB
    PROXY <--> A1
    PROXY <--> A2
    PROXY <--> SNMP
    PROXY <--> VM
```

#### Proxy data flow

1. Zabbix Server sends monitoring configuration to Proxy.
2. Proxy receives and caches the configuration.
3. Proxy collects metrics from monitored devices.
4. Proxy temporarily buffers the collected data.
5. Proxy sends collected data to Zabbix Server.
6. Server processes the received values and stores them in its database.

#### Proxy buffering in Zabbix 7.0

Zabbix 7.0 introduces a memory buffer.

|Mode|Description|
|---|---|
|`disk`|Uses the local database for buffering|
|`memory`|Stores unsent data in memory|
|`hybrid`|Uses memory and flushes data to the database when necessary|

Recommended configuration for new deployments:

```
ProxyBufferMode=hybrid
ProxyMemoryBufferSize=128M
```

The memory size is an example and should be adjusted according to monitoring volume.

**Important:** Existing installations upgraded to 7.0 may retain disk buffering as their default. Hybrid mode protects buffered data by flushing it to the database when required. Memory-only mode does not provide the same protection against data loss.

### 2.3 Zabbix Agent

Zabbix Agent is installed on monitored Linux or Windows hosts.

It collects operating system and application metrics.

Typical monitoring metrics include:

|Category|Examples|
|---|---|
|CPU|CPU utilization, load average|
|Memory|Total memory, available memory|
|Disk|Disk usage, free space, I/O|
|Network|Interface traffic, packet errors|
|Processes|Running processes, process count|
|Services|Service status|
|Filesystem|Mount points, filesystem usage|
|Applications|Custom application metrics|

Agent communication supports two monitoring modes:

- Passive checks
- Active checks

These modes have different communication directions and firewall requirements.

### 2.4 Zabbix Agent 2

Agent 2 is the newer generation of Zabbix Agent.

Its main advantage is its plugin-based architecture.

|Feature|Agent 1|Agent 2|
|---|---|---|
|Core architecture|Traditional agent|Plugin-based architecture|
|Passive checks|Supported|Supported|
|Active checks|Supported|Supported|
|Custom plugins|External extensions|Native plugin framework|
|Concurrent processing|Traditional worker model|Improved concurrency model|
|Monitoring integrations|Standard capabilities|Expanded plugin integrations|

Agent 2 is useful when monitoring databases, applications and services through specialized plugins.

### 2.5 Database

The database is the persistent storage layer of Zabbix.

Supported database platforms include:

- MySQL
- MariaDB
- PostgreSQL
- Oracle (for supported configurations)

The database stores:

|Data category|Examples|
|---|---|
|Configuration|Hosts, items, triggers, templates|
|History|Collected monitoring values|
|Trends|Aggregated historical values|
|Events|Trigger and discovery events|
|Alerts|Notification records|
|Users|Accounts and permissions|
|Audit|Administrative operations|

#### Main database tables

|Table|Purpose|
|---|---|
|`hosts`|Host configuration|
|`items`|Monitoring item definitions|
|`triggers`|Trigger definitions|
|`functions`|Trigger expression functions|
|`history`|Numeric floating-point history|
|`history_uint`|Numeric unsigned integer history|
|`history_str`|String history|
|`history_text`|Text history|
|`history_log`|Log history|
|`trends`|Aggregated numeric trends|
|`trends_uint`|Aggregated unsigned integer trends|
|`events`|Monitoring events|
|`problem`|Current problem records|
|`alerts`|Notification records|
|`users`|User information|
|`hosts_groups`|Host-group relationships|

**Important database concepts:**

- History stores detailed monitoring values.
- Trends store hourly aggregated numeric data.
- Events record monitoring state changes.
- Housekeeping removes data according to retention policies.

Database performance is especially important for large monitoring environments.

### 2.6 Web Frontend

The Web Frontend provides the user interface for Zabbix.

Typical deployment:

```
Browser
   |
   | HTTP / HTTPS
   |
Nginx / Apache
   |
PHP-FPM
   |
Zabbix Frontend
   |
   +---- Database
   |
   +---- Zabbix Server API
```

Main responsibilities:

- Host and template management
- Item and trigger configuration
- Dashboard visualization
- Latest data
- Problem management
- Alert and action configuration
- User management
- Graphs and reports
- Zabbix API access

The frontend is not the monitoring engine. The actual monitoring and event processing are performed by Zabbix Server.

### 2.7 Zabbix Web Service

Zabbix Web Service is an additional component used for scheduled report generation.

It works with the Zabbix Server reporting processes and a browser engine to generate PDF reports.

It is not required for basic monitoring.

## 3. Monitoring Communication Modes

One of the most important concepts in Zabbix architecture is the difference between active and passive checks.

### 3.1 Passive Checks

In passive checks, Zabbix Server or Proxy initiates the connection to the agent.

```mermaid
sequenceDiagram
    participant S as Zabbix Server / Proxy
    participant A as Zabbix Agent

    S->>A: Request monitoring item
    A-->>S: Return metric value
    S->>S: Process and store value
```

Example:

```
Zabbix Server
      |
      | TCP connection to port 10050
      |
Zabbix Agent
      |
      | Return CPU utilization
      |
Zabbix Server
```

Characteristics:

- Server/Proxy initiates the connection.
- Agent listens for incoming requests.
- Default Agent port: TCP 10050.
- Requires inbound connectivity from Server/Proxy to Agent.

Typical configuration:

Agent:

```
Server=10.10.10.10
ListenPort=10050
```

### 3.2 Active Checks

In active checks, the agent initiates the connection to Zabbix Server or Proxy.

```mermaid
sequenceDiagram
    participant A as Zabbix Agent
    participant S as Zabbix Server / Proxy

    A->>S: Request active check configuration
    S-->>A: Return monitoring item configuration
    A->>A: Collect monitoring metrics
    A->>S: Send collected values
    S->>S: Process and store values
```

Characteristics:

- Agent initiates the connection.
- Agent requests monitoring configuration.
- Agent collects and sends metrics periodically.
- Default Server/Proxy port: TCP 10051.
- Useful when monitored hosts are behind firewalls or NAT.

Typical configuration:

```
ServerActive=10.10.10.10:10051
Hostname=linux-server-01
```

### 3.3 Passive vs Active comparison

|Comparison|Passive|Active|
|---|---|---|
|Connection initiator|Server / Proxy|Agent|
|Data collection request|Server / Proxy|Agent collects independently|
|Agent listens|Yes|Not required for active checks|
|Default port|10050|10051 on Server/Proxy|
|Firewall requirement|Allow Server/Proxy to Agent|Allow Agent to Server/Proxy|
|Configuration|Server/Proxy|Agent requests configuration|
|Suitable for|Directly accessible hosts|Restricted network environments|

**Practical recommendation:** Active checks are often easier to deploy across firewalls because monitored hosts only need outbound connectivity to the Server or Proxy.

## 4. Network Ports

The following are default ports. Actual ports can be changed in configuration.

|Component|Port|Protocol|Purpose|
|---|---|---|---|
|Zabbix Server|10051|TCP|Incoming connections from Proxy, active Agent and Sender|
|Zabbix Proxy|10051|TCP|Incoming connections from active Agent and Sender|
|Zabbix Agent|10050|TCP|Passive Agent checks|
|Zabbix Agent 2|10050|TCP|Passive Agent checks|
|Web Frontend|80|HTTP|Web access|
|Web Frontend|443|HTTPS|Secure web access|
|MySQL / MariaDB|3306|TCP|Database access|
|PostgreSQL|5432|TCP|Database access|
|Java Gateway|10052|TCP|Java monitoring|
|Zabbix Web Service|10053|TCP|Report generation communication|

### Communication direction

|Source|Destination|Port|Purpose|
|---|---|---|---|
|Administrator|Web Frontend|443|Dashboard and administration|
|Web Frontend|Database|3306 / 5432|Database queries|
|Web Frontend|Server|10051|API communication, where configured|
|Server|Passive Proxy|10051|Configuration and data communication|
|Proxy|Server|10051|Active Proxy communication|
|Server / Proxy|Passive Agent|10050|Metric collection|
|Active Agent|Server / Proxy|10051|Active check configuration and data|
|Server|Java Gateway|10052|Java monitoring|

Firewall rules must reflect the selected active/passive communication modes.

## 5. End-to-End Data Flow

Understanding the complete monitoring data flow is essential for troubleshooting.

### 5.1 Monitoring through a Proxy

```mermaid
flowchart TD
    A["Monitored Host"]
    B["Zabbix Agent"]
    C["Zabbix Proxy"]
    D["Proxy Buffer / Local Database"]
    E["Zabbix Server"]
    F["Preprocessing"]
    G["Trigger Evaluation"]
    H[("Central Database")]
    I["Event Processing"]
    J["Alert / Notification"]
    K["Web Frontend"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    F --> H
    G --> I
    I --> H
    I --> J
    H --> K
```

### 5.2 Step-by-step explanation

|Step|Component|Operation|
|---|---|---|
|1|Agent|Collects CPU, memory, disk and application metrics|
|2|Proxy|Receives monitoring data|
|3|Proxy Buffer|Temporarily stores collected values|
|4|Server|Receives data from Proxy|
|5|Preprocessing|Converts, filters and transforms values|
|6|Trigger Engine|Evaluates monitoring conditions|
|7|Database|Stores history and related records|
|8|Event Processing|Generates problem and recovery events|
|9|Alert Manager|Executes configured actions|
|10|Notification|Sends alerts to administrators|
|11|Frontend|Displays latest data, graphs and problems|

Note: This is a logical workflow, not a strict statement that every database write occurs after trigger evaluation. Zabbix uses concurrent internal processes.

### 5.3 Direct Agent Monitoring

A Proxy is optional.

```mermaid
flowchart LR
    A["Zabbix Agent"] --> B["Zabbix Server"]
    B --> C["Preprocessing"]
    C --> D[("Database")]
    C --> E["Trigger Evaluation"]
    E --> F["Events / Alerts"]
```

In a small environment, Server can communicate directly with Agents and monitored devices.

## 6. Configuration Synchronization

Configuration synchronization is another important part of Zabbix architecture.

For example, when an administrator creates a new monitoring item:

1. Administrator creates the item through the Web Frontend.
2. Frontend writes the configuration into the central database.
3. Zabbix Server reads the updated configuration.
4. Server updates its in-memory configuration cache.
5. If the monitored host belongs to a Proxy, Server synchronizes the relevant configuration to that Proxy.
6. Proxy updates its own configuration cache.
7. Proxy starts collecting the new monitoring item.

### Configuration synchronization architecture

```mermaid
flowchart TD
    A["Administrator"]
    B["Web Frontend"]
    C[("Central Database")]
    D["Zabbix Server Configuration Cache"]
    E["Zabbix Proxy Configuration Cache"]
    F["Monitoring Process"]

    A --> B
    B --> C
    C --> D
    D --> E
    D --> F
    E --> F
```

Configuration changes are not necessarily applied instantly because the Server and Proxy maintain in-memory caches.

Useful parameters:

```
# Zabbix Server
CacheUpdateFrequency=10
```

The value above is the default interval in seconds.

Runtime control:

```
zabbix_server -R config_cache_reload
```

For a Proxy:

```
zabbix_proxy -R config_cache_reload
```

Use these commands when you need to reload configuration without restarting the service.

## 7. Zabbix Process Architecture

Zabbix Server and Proxy are multi-process applications.

Each process type handles a specific monitoring function.

### 7.1 Server process groups

|Category|Main processes|Responsibility|
|---|---|---|
|Data Collection|poller, agent poller, unreachable poller|Collect monitoring data|
|Specialized Collection|snmp poller, ipmi poller, java poller, odbc poller|Collect specialized metrics|
|Network Monitoring|icmp pinger|ICMP checks|
|Incoming Data|trapper, snmp trapper|Receive incoming data|
|Data Processing|preprocessing manager, preprocessing worker|Process monitoring values|
|Database|history syncer, housekeeper|Write and clean historical data|
|Configuration|configuration syncer|Maintain configuration cache|
|Discovery|discovery manager, discovery worker|Network discovery|
|Alerting|alerter, escalator|Send notifications and process escalations|
|Proxy Management|proxy poller, proxy group manager|Manage proxy communication|
|Scheduling|timer|Execute scheduled operations|
|High Availability|ha manager|Manage Server HA|

### 7.2 Proxy process groups

|Category|Main processes|Responsibility|
|---|---|---|
|Data Collection|poller, agent poller, unreachable poller|Collect monitoring data|
|Specialized Collection|snmp poller, ipmi poller, java poller|Collect specialized metrics|
|Network Monitoring|icmp pinger|ICMP checks|
|Incoming Data|trapper, snmp trapper|Receive incoming data|
|Data Processing|preprocessing manager, preprocessing worker|Process monitoring values|
|Database|history syncer, housekeeper|Store and clean local data|
|Configuration|configuration syncer|Maintain configuration cache|
|Discovery|discovery manager, discovery worker|Network discovery|
|Proxy Communication|data sender|Send collected data to Server|
|Availability|availability manager|Track monitored host availability|

**Important distinctions:**

- `proxy poller` belongs to Server and handles passive Proxy communication.
- `data sender` belongs to Proxy and sends monitoring data to Server.
- `history syncer` writes monitoring history to the local database or storage layer.
- `unreachable poller` handles checks for unavailable hosts/interfaces; its existence does not automatically indicate a problem.

Actual process availability and names should be checked against the exact Zabbix version and configuration.

## 8. High Availability and Distributed Architecture

### 8.1 Zabbix Server High Availability

Zabbix Server supports native high availability.

A typical architecture:

```mermaid
flowchart TB
    PROXY["Zabbix Proxies"]
    LB["Load Balancer / Stable Server Endpoint"]
    S1["Zabbix Server Node 1<br/>Active"]
    S2["Zabbix Server Node 2<br/>Standby"]
    DB[("Shared Central Database")]
    WEB["Web Frontend"]

    PROXY --> LB
    LB --> S1
    LB -.-> S2
    S1 <--> DB
    S2 <--> DB
    WEB <--> DB
```

Key points:

- One Server node is active at a time.
- Other nodes remain on standby.
- Standby nodes monitor the active node.
- If the active node fails, another node can become active.
- All nodes use the same central database.
- Proxies and Agents should use a stable Server address or appropriate HA configuration.

Native Server HA does not automatically provide database HA. Database availability must be designed separately.

### 8.2 Proxy High Availability

Zabbix 7.0 supports Proxy groups and load balancing.

A simplified architecture:

```mermaid
flowchart TD
    SERVER["Zabbix Server"]
    GROUP["Proxy Group"]
    P1["Proxy 1"]
    P2["Proxy 2"]
    P3["Proxy 3"]
    HOSTS["Monitored Hosts"]

    SERVER <--> GROUP
    GROUP --> P1
    GROUP --> P2
    GROUP --> P3
    P1 --> HOSTS
    P2 --> HOSTS
    P3 --> HOSTS
```

Proxy groups help distribute monitored hosts across proxies and provide failover capabilities.

Important considerations:

- Proxy group configuration
- Proxy availability
- Host reassignment
- Monitoring load distribution
- Network connectivity
- Local buffering and data retention

## 9. Performance and Capacity Planning

Zabbix performance depends on several factors:

1. Number of monitored hosts.
2. Number of monitoring items.
3. Monitoring intervals.
4. Number of collected values per second (NVPS).
5. Preprocessing workload.
6. Database performance.
7. History retention.
8. Proxy communication.
9. Trigger complexity.
10. Alert and event processing.

### 9.1 Important Server processes to monitor

|Process|Internal item key|What to monitor|
|---|---|---|
|Poller|`zabbix[process,poller,avg,busy]`|Polling capacity|
|Unreachable poller|`zabbix[process,unreachable poller,avg,busy]`|Unavailable host checks|
|Trapper|`zabbix[process,trapper,avg,busy]`|Incoming data processing|
|History syncer|`zabbix[process,history syncer,avg,busy]`|Database write workload|
|Preprocessing worker|`zabbix[process,preprocessing worker,avg,busy]`|Preprocessing workload|
|Housekeeper|`zabbix[process,housekeeper,avg,busy]`|Cleanup workload|
|Alerter|`zabbix[process,alerter,avg,busy]`|Notification workload|
|Configuration syncer|`zabbix[process,configuration syncer,avg,busy]`|Configuration synchronization|

For Proxy:

```
zabbix[process,data sender,avg,busy]
zabbix[process,poller,avg,busy]
zabbix[process,unreachable poller,avg,busy]
zabbix[process,history syncer,avg,busy]
zabbix[process,preprocessing worker,avg,busy]
```

The exact internal item key support depends on the process type and component.

### 9.2 Understanding busy percentage

|Busy percentage|Interpretation|
|---|---|
|0–30%|Usually sufficient capacity|
|30–60%|Normal to moderate utilization|
|60–80%|Monitor workload growth|
|80–90%|Potential capacity constraint|
|90–100%|High utilization; investigate|

These are operational guidelines, not official Zabbix thresholds.

A process consistently approaching 100% may indicate that it cannot handle its workload efficiently.

Do not increase process counts blindly. First identify the bottleneck.

### 9.3 Important performance metrics

|Metric|Purpose|
|---|---|
|NVPS|Number of values processed per second|
|Queue size|Number of delayed monitoring checks|
|Process busy percentage|Worker utilization|
|Database write latency|Database performance|
|Proxy delay|Data transmission delay|
|History cache utilization|History cache pressure|
|Value cache utilization|Value cache pressure|
|Configuration cache utilization|Configuration memory usage|
|Network latency|Communication performance|
|CPU utilization|Host resource utilization|
|Memory utilization|Memory pressure|
## 10. Official Documentation

For detailed technical information, refer to the official Zabbix 7.0 documentation.

|Topic|Documentation|
|---|---|
|Zabbix Overview|[https://www.zabbix.com/documentation/7.0/en/manual/introduction](https://www.zabbix.com/documentation/7.0/en/manual/introduction)|
|Server|[https://www.zabbix.com/documentation/7.0/en/manual/concepts/server](https://www.zabbix.com/documentation/7.0/en/manual/concepts/server)|
|Server Processes|[https://www.zabbix.com/documentation/7.0/en/manual/concepts/server](https://www.zabbix.com/documentation/7.0/en/manual/concepts/server)|
|Proxy|[https://www.zabbix.com/documentation/7.0/en/manual/concepts/proxy](https://www.zabbix.com/documentation/7.0/en/manual/concepts/proxy)|
|Agent|[https://www.zabbix.com/documentation/7.0/en/manual/concepts/agent](https://www.zabbix.com/documentation/7.0/en/manual/concepts/agent)|
|Agent 2|[https://www.zabbix.com/documentation/7.0/en/manual/concepts/agent2](https://www.zabbix.com/documentation/7.0/en/manual/concepts/agent2)|
|Active and Passive Checks|[https://www.zabbix.com/documentation/7.0/en/manual/appendix/items/activepassive](https://www.zabbix.com/documentation/7.0/en/manual/appendix/items/activepassive)|
|High Availability|[https://www.zabbix.com/documentation/7.0/en/manual/concepts/server/ha](https://www.zabbix.com/documentation/7.0/en/manual/concepts/server/ha)|
|Proxy Groups|[https://www.zabbix.com/documentation/7.0/en/manual/distributed_monitoring/proxies/ha](https://www.zabbix.com/documentation/7.0/en/manual/distributed_monitoring/proxies/ha)|

**Document purpose:** This document provides a technical foundation for understanding, deploying, operating and troubleshooting Zabbix 7.0 in enterprise monitoring environments.
