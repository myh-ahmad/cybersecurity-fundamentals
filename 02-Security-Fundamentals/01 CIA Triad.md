
# 01. CIA Triad

The **CIA Triad** is a fundamental model in information security that defines three core objectives for protecting information and digital assets: Confidentiality, Integrity, and Availability.

It provides a foundation for designing security policies, implementing security controls, and evaluating the effectiveness of information security measures.

## The Three Core Principles

The CIA Triad consists of three interconnected security principles:

| Principle | Primary Objective |
|---|---|
| **Confidentiality** | Prevent unauthorized access to information. |
| **Integrity** | Protect information from unauthorized modification or destruction. |
| **Availability** | Ensure information and systems remain accessible when needed. |

## How the CIA Triad Works

These three principles work together to provide comprehensive information protection.

- **Confidentiality** ensures that information is accessible only to authorized individuals and systems.
- **Integrity** ensures that information remains accurate, complete, and trustworthy.
- **Availability** ensures that authorized users can access information and services when required.

A failure in any one of these principles can compromise the security of an organization.



## CIA Triad Visualization

The CIA Triad consists of three interconnected security principles. Each principle represents an essential objective of information security.

```text
                    ┌───────────────────┐
                    │    CIA TRIAD      │
                    │                   │
                    │ Information       │
                    │ Security Model    │
                    └─────────┬─────────┘
                              │
             ┌────────────────┼────────────────┐
             │                │                │
             ▼                ▼                ▼
    ┌────────────────┐ ┌──────────────┐ ┌────────────────┐
    │ CONFIDENTIALITY│ │  INTEGRITY   │ │  AVAILABILITY  │
    └───────┬────────┘ └──────┬───────┘ └───────┬────────┘
            │                │                 │
            ▼                ▼                 ▼
     Protect data       Maintain data     Ensure access
     from unauthorized  accuracy and      to systems and
     disclosure         consistency       information
```

### How They Work Together

```text
       CONFIDENTIALITY
              │
              │
              ▼
       Protect Information
              │
              ▼
    ┌─────────────────────┐
    │                     │
    │     INFORMATION     │
    │       SECURITY      │
    │                     │
    └─────────────────────┘
              ▲
              │
       ┌──────┴──────┐
       │             │
       ▼             ▼
  INTEGRITY     AVAILABILITY
       │             │
       ▼             ▼
  Trustworthy    Accessible
  Information    Information
```


## Real-World Example

Consider an online banking system:

- **Confidentiality:** Only authorized users can access their banking information.
- **Integrity:** Transaction records and account balances cannot be modified without authorization.
- **Availability:** Customers can access banking services when they need them.

## Importance of the CIA Triad

The CIA Triad helps organizations:

- Establish fundamental security requirements.
- Identify weaknesses in information protection.
- Select appropriate security controls.
- Evaluate security risks and potential impacts.
- Maintain trust in digital systems and information.

## Individual Principles

Each component of the CIA Triad is explained in a separate document:

- [03. Confidentiality](03%20Confidentiality.md)
- [04. Integrity](04%20Integrity.md)
- [05. Availability](05%20Availability.md)

## Key Takeaway

The CIA Triad provides a foundational framework for information security. Effective security requires protecting information from unauthorized disclosure, maintaining its integrity, and ensuring its availability to authorized users.

---

**Category:** Security Fundamentals  
**Topic:** CIA Triad  
**Focus:** Core Information Security Objectives


