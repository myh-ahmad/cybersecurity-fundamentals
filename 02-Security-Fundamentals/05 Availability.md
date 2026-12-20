
# 05. Availability

**Availability** is a fundamental principle of information security that ensures information, systems, applications, and services remain accessible and operational for authorized users whenever they are needed.

Its primary objective is to prevent disruptions and ensure reliable access to digital resources.

## 1. How Availability Works

Availability ensures that authorized users can access systems and information without unnecessary interruptions.

```text
                 AVAILABILITY
                      |
                      v
            ┌────────────────────┐
            │   DIGITAL SYSTEM   │
            │                    │
            │ Data / Applications│
            └─────────┬──────────┘
                      |
               System Status
                      |
             ┌────────┴────────┐
             |                 |
             v                 v
       ┌───────────┐     ┌───────────┐
       │ AVAILABLE │     │UNAVAILABLE│
       └─────┬─────┘     └─────┬─────┘
             |                 |
             v                 v
       Users can access   Service disruption
       required services  or system failure
```

## 2. Examples of Availability

Availability is essential in many real-world environments:

- **Banking:** Ensuring customers can access online banking and perform transactions.
- **Healthcare:** Keeping hospital systems and electronic medical records accessible.
- **E-Commerce:** Maintaining online stores so customers can browse and purchase products.
- **Education:** Ensuring students and teachers can access learning management systems.
- **Cloud Computing:** Keeping hosted applications, databases, and storage services operational.
- **Communication:** Maintaining access to email, messaging, and communication platforms.

## 3. Security Controls for Availability

Organizations implement different controls to maintain system availability.

| Security Control | Purpose |
|---|---|
| Backups | Help recover lost or damaged information. |
| Redundancy | Provides alternative components when primary components fail. |
| Load Balancing | Distributes incoming traffic across multiple servers. |
| Failover Systems | Automatically or manually switch operations to backup systems. |
| Disaster Recovery | Restores critical systems after major disruptions. |
| DDoS Protection | Helps defend services against distributed denial-of-service attacks. |
| Monitoring | Detects system failures, performance issues, and service disruptions. |
| Patching and Maintenance | Reduces vulnerabilities and helps prevent avoidable failures. |

## 4. Availability Through Redundancy

Redundancy means maintaining additional resources or components so that a system can continue operating when one component fails.

```text
              USER REQUEST
                    |
                    v
           ┌─────────────────┐
           │  LOAD BALANCER  │
           └────────┬────────┘
                    |
             ┌──────┴──────┐
             |             |
             v             v
       ┌──────────┐  ┌──────────┐
       │ SERVER 1 │  │ SERVER 2 │
       │ PRIMARY  │  │ BACKUP   │
       └────┬─────┘  └────┬─────┘
            |             |
            v             v
        Operating     Available if
         normally     Server 1 fails
```

**Example:** If one server experiences a hardware failure, another healthy server can continue handling requests, depending on the system's failover configuration.

## 5. Threats to Availability

Several threats can disrupt access to systems and information:

- **Denial-of-Service (DoS):** Overwhelming a service with traffic or requests to make it unavailable.
- **Distributed Denial-of-Service (DDoS):** Using multiple systems to overwhelm a target service.
- **Ransomware:** Encrypting or otherwise disrupting access to important data and systems.
- **Hardware Failure:** Problems involving storage devices, servers, network equipment, or other components.
- **Power Outages:** Interruptions in electrical supply that affect system operations.
- **Natural Disasters:** Floods, fires, earthquakes, and other events that damage infrastructure.
- **Software Failures:** Application crashes, bugs, and faulty updates that interrupt services.
- **Human Error:** Accidental deletion, incorrect configurations, or unintended service interruptions.

## 6. Best Practices

To maintain availability:

1. Maintain regular and tested backups.
2. Implement redundant infrastructure for critical systems.
3. Use load balancing where appropriate.
4. Monitor system health and service performance.
5. Develop disaster recovery and business continuity plans.
6. Apply security patches and perform regular maintenance.
7. Implement appropriate DDoS protection.
8. Test failover and recovery procedures.
9. Establish recovery objectives for critical services.

## 7. Important Availability Metrics

Organizations use several metrics to measure and plan system availability.

| Metric | Definition |
|---|---|
| Uptime | The period during which a system or service is operational. |
| Downtime | The period during which a system or service is unavailable. |
| SLA | A service-level agreement defining expected service performance and availability. |
| RTO | Recovery Time Objective: the target time for restoring a service after disruption. |
| RPO | Recovery Point Objective: the maximum targeted amount of data loss measured in time. |

### Example: RTO and RPO

Suppose an organization defines:

- **RTO: 4 hours** — The service should be restored within four hours.
- **RPO: 1 hour** — The organization aims to limit data loss to a maximum of one hour of changes.

These objectives help organizations prepare for service disruptions and plan recovery strategies.

## 8. Availability in the CIA Triad

Availability is one of the three core objectives of the CIA Triad.

```text
             ┌───────────────────┐
             │     CIA TRIAD     │
             └─────────┬─────────┘
                       |
          ┌────────────┼────────────┐
          |            |            |
          v            v            v
    ┌──────────┐ ┌──────────┐ ┌──────────┐
    │    C     │ │    I     │ │    A     │
    │          │ │          │ │          │
    │Confiden- │ │Integrity │ │Availabil-│
    │ tiality  │ │          │ │   ity    │
    └──────────┘ └──────────┘ └────┬─────┘
                                   |
                                   v
                            Ensure reliable
                            access to systems
                            and information
```

## Key Takeaway

Availability ensures that authorized users can access information and services when needed. Through redundancy, backups, monitoring, disaster recovery, and resilient infrastructure, organizations can reduce service interruptions and maintain reliable operations.

---

**Category:** Security Fundamentals  
**Parent Topic:** CIA Triad  
**Principle:** Availability
