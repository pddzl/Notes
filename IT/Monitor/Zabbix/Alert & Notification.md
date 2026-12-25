## 1. Overall Architecture

The simplest mental model of Zabbix alerting is:

```
Metric / Item
     │
     ▼
Trigger Expression
     │
     │ Condition becomes TRUE
     ▼
Problem Event
     │
     ▼
Action Evaluation
     │
     ├── Action Conditions
     │
     ├── Event Source
     │
     ├── Severity
     │
     ├── Host / Host Group
     │
     └── Other Conditions
     │
     ▼
Operation
     │
     ├── Recipient (User / User Group)
     ├── Media Type
     └── Operation Steps / Escalation
     │
     ▼
User Media Configuration
     │
     ▼
Notification Delivery
     │
     └── Email / DingTalk / WeChat / SMS / Webhook
```

The complete process can be divided into five major stages:

1. **Data Collection:** Items collect monitoring data.
    
2. **Problem Detection:** Triggers evaluate the collected data.
    
3. **Event Generation:** Trigger state changes generate events.
    
4. **Notification Decision:** Actions evaluate events and execute operations.
    
5. **Notification Delivery:** Media types deliver messages to recipients.
    

---

## 2. Item – Collect Monitoring Data

An Item is responsible for collecting and storing monitoring data.

For example:

```
system.cpu.util = 95%
```

The basic relationship is:

```
Host
 └── Item
      └── system.cpu.util
```

An Item defines what data Zabbix collects, how it collects it, and how frequently it collects it.

**Important:** An Item normally does not directly send notifications. It provides data for trigger evaluation.

---

## 3. Trigger – Detect Problems

A Trigger evaluates collected Item values against a defined expression.

For example:

```
last(/server/system.cpu.util)>90
```

If CPU utilization exceeds 90%, the expression evaluates to TRUE.

```
CPU = 95%
     │
     ▼
Trigger Expression
     │
     ▼
TRUE
     │
     ▼
Trigger State: OK → PROBLEM
```

A Trigger can have two primary states:

|State|Meaning|
|---|---|
|OK|The trigger condition is not satisfied|
|PROBLEM|The trigger condition is satisfied|

### Trigger state transition

```
stateDiagram-v2
    [*] --> OK
    OK --> PROBLEM: Problem expression becomes TRUE
    PROBLEM --> OK: Recovery condition is satisfied
```

**Important:** A Trigger detects a problem, but it does not decide who receives a notification.

---

## 4. Event – Record Trigger State Changes

When a Trigger changes state, Zabbix generates an Event.

For example:

```
Trigger: CPU utilization is too high

OK → PROBLEM
       │
       ▼
  Problem Event
```

A Problem Event contains information such as:

- Event ID
    
- Event source and object
    
- Related Trigger
    
- Host information
    
- Event name
    
- Severity
    
- Event timestamp
    
- Event value
    

### Problem Event vs. Recovery Event

Zabbix generates different events for problem detection and recovery.

|Event|Description|
|---|---|
|Problem Event|Generated when a Trigger enters PROBLEM state|
|Recovery Event|Generated when a Trigger returns to OK state|

Example:

```
10:00 CPU = 95%
      │
      ▼
  Problem Event

10:01 CPU = 40%
      │
      ▼
  Recovery Event
```

A Recovery Event is associated with the original Problem Event.

**Important:** An Event is a record of something that happened. It is not the notification itself.

---

## 5. Action – Decide What to Do With an Event

An Action defines what Zabbix should do when an event matches its conditions.

For trigger-based notifications, the Action evaluates Problem Events and can also define recovery and update operations.

For example, an Action might have these conditions:

```
Event Source = Trigger
AND
Event Severity >= High
AND
Host Group = Production
```

The evaluation process:

```
flowchart TD
    A["Problem Event"] --> B["Action Conditions"]
    B --> C{"All conditions match?"}
    C -->|Yes| D["Execute Operations"]
    C -->|No| E["No operation"]
    D --> F["Notification / Other Action"]
```

### Common Action Conditions

|Condition|Example|
|---|---|
|Event Source|Trigger|
|Event Severity|High or higher|
|Host Group|Production|
|Host|Specific server|
|Trigger|CPU utilization too high|
|Event Name|Database unavailable|
|Time Period|Working hours|

The available conditions depend on the Action event source and Zabbix configuration.

### Trigger vs. Action

This is one of the most important concepts:

|Trigger|Action|
|---|---|
|Detects a problem|Decides what to do|
|Evaluates monitoring data|Evaluates generated events|
|Changes state between OK and PROBLEM|Executes operations|
|Does not determine notification recipients|Defines recipients and delivery behavior|

**Trigger ≠ Notification.**

---

## 6. Operation – Define What Happens

An Operation defines the actual task performed by an Action.

For notification Actions, common operations include:

```
Action
 └── Operations
      ├── Send message to User A
      ├── Send message to User Group "SRE"
      └── Send message using selected Media Types
```

For example:

```
Problem Event
      │
      ▼
Action Conditions
      │
      ├── Severity >= High
      ├── Host Group = Production
      │
      ▼
Operation
      │
      ├── Recipient = SRE User Group
      ├── Media Type = DingTalk
      └── Send Message
```

### Operation Types

Zabbix Actions can perform different operations, not just send notifications.

Examples:

- Send message
    
- Remote command
    
- Add host to a host group
    
- Remove host from a host group
    
- Enable or disable host
    

The available operations depend on the Action type.

---

## 7. User, Media and Media Type – Deliver Notifications

Three concepts need to be distinguished.

### 7.1 User

A User is the notification recipient.

For example:

```
User: Alice
```

### 7.2 Media

Media defines how a particular user can receive notifications.

For example:

```
User: Alice
 └── Media
      ├── Email: alice@example.com
      ├── DingTalk: Alice's webhook/contact
      └── SMS: Alice's phone number
```

A user can configure multiple media entries, each with its own destination, active period and severity settings.

### 7.3 Media Type

A Media Type defines the delivery mechanism.

Examples:

- Email
    
- SMS
    
- Webhook
    
- Custom scripts
    
- DingTalk integration
    
- WeChat integration
    

For example:

```
Action Operation
      │
      ▼
Recipient = Alice
Media Type = DingTalk
      │
      ▼
Alice's DingTalk Media Configuration
      │
      ▼
DingTalk Integration
      │
      ▼
DingTalk Notification
```

### Relationship between the three

|Component|Responsibility|
|---|---|
|User|Who receives the notification|
|Media|Where and when the user can receive it|
|Media Type|How Zabbix delivers the message|

**Important:** Configuring a Media Type alone does not mean users will automatically receive notifications. The user must also have an appropriate Media configuration, and the Action operation must select the relevant recipient and media type.

---

## 8. Recovery – Handle Problem Resolution

Recovery is a separate stage of the notification workflow.

When a problem is resolved, Zabbix generates a Recovery Event.

An Action can define separate Recovery Operations to notify users that the problem has been resolved.

Example:

```
10:00 CPU = 95%
      │
      ▼
Trigger: PROBLEM
      │
      ▼
Problem Event
      │
      ▼
Action
      │
      ▼
DingTalk: CPU usage is too high

       ... Later ...

10:10 CPU = 40%
      │
      ▼
Trigger: OK
      │
      ▼
Recovery Event
      │
      ▼
Recovery Operations
      │
      ▼
DingTalk: CPU usage has recovered
```

### Problem vs. Recovery Operations

|Operation|Purpose|
|---|---|
|Operations|Handle the initial problem event|
|Recovery Operations|Handle the recovery event|
|Update Operations|Handle updates to an existing problem|

These operations can be configured separately within an Action.

### Recovery Workflow

```
flowchart TD
    A["Trigger State = PROBLEM"] --> B["Problem Event"]
    B --> C["Action"]
    C --> D["Problem Operations"]
    D --> E["Send Problem Notification"]

    E --> F["Problem Resolved"]
    F --> G["Trigger State = OK"]
    G --> H["Recovery Event"]
    H --> I["Recovery Operations"]
    I --> J["Send Recovery Notification"]
```

**Important:** A recovery notification is not simply another execution of the original Problem Operation. It is handled through the Action's Recovery Operations.

---

## 9. Complete Example – CPU High Alert

Let's put everything together.

### Scenario

A production server has CPU utilization above 90%.

Expected behavior:

- Notify the SRE team when CPU usage is too high.
    
- Send notifications through DingTalk.
    
- Notify the SRE team again when CPU usage returns to normal.
    

### Configuration

**1. Item**

```
Name: CPU utilization
Key: system.cpu.util
Type: Zabbix agent
```

**2. Trigger**

```
last(/server/system.cpu.util)>90
```

**3. Action Conditions**

```
Event Source = Trigger
AND
Event Severity >= High
AND
Host Group = Production
```

**4. Problem Operations**

```
Send message to User Group: SRE
Send only using Media Type: DingTalk
```

**5. Recovery Operations**

```
Send recovery message to User Group: SRE
Send only using Media Type: DingTalk
```

### Complete Mermaid Flowchart

```
flowchart TD
    A["Item: system.cpu.util = 95%"] --> B["Trigger Expression"]
    B --> C{"CPU > 90%?"}

    C -->|No| D["Trigger = OK"]
    C -->|Yes| E["Trigger = PROBLEM"]

    E --> F["Generate Problem Event"]
    F --> G["Evaluate Action Conditions"]

    G --> H{"Conditions Match?"}
    H -->|No| I["No Notification"]
    H -->|Yes| J["Execute Problem Operations"]

    J --> K["Recipient: SRE Group"]
    K --> L["Media Type: DingTalk"]
    L --> M["Send Problem Notification"]

    M --> N["CPU Returns to Normal"]
    N --> O["Trigger = OK"]
    O --> P["Generate Recovery Event"]
    P --> Q["Execute Recovery Operations"]
    Q --> R["Send Recovery Notification"]
```

---

## 10. Final Mental Model

Remember these responsibilities:

|Component|Key Question|Responsibility|
|---|---|---|
|Item|What is the current value?|Collect data|
|Trigger|Is there a problem?|Detect problems|
|Event|What happened?|Record state changes|
|Action|Should Zabbix handle this event?|Evaluate conditions|
|Operation|What should Zabbix do?|Execute tasks|
|User|Who receives the notification?|Identify recipients|
|Media|Where and when can the user receive it?|Define delivery destination and availability|
|Media Type|How is the notification delivered?|Deliver messages|

### The complete chain

```
Item
 │
 ▼
Trigger
 │
 │ State changes
 ▼
Event
 │
 ▼
Action
 │
 │ Conditions match
 ▼
Operation
 │
 │ Recipient + Media Type
 ▼
User Media
 │
 ▼
External Notification System
 │
 ▼
Email / DingTalk / WeChat / SMS / Webhook
```

### Three things to remember

1. **Trigger detects; Event records.**
    
2. **Action decides; Operation executes.**
    
3. **User Media + Media Type deliver the notification.**
    

Once you understand these relationships, the Zabbix alerting architecture becomes much easier to troubleshoot and maintain.