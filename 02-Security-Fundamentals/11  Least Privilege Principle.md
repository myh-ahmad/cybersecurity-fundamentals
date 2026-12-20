
# 11. Least Privilege Principle

## What Is the Principle of Least Privilege?

The **Principle of Least Privilege (PoLP)** is a security principle that states every user, application, process, or system should receive only the minimum permissions necessary to perform its required tasks.

It limits unnecessary access and reduces the risk of accidental damage, unauthorized activities, and security breaches.

**In simple terms:** Give users and systems only the permissions they need — nothing more.

## How Least Privilege Works

```text
        User / Application
                |
                v
       Identify Required Tasks
                |
                v
       Determine Necessary Access
                |
                v
       Grant Minimum Permissions
                |
                v
        Perform Authorized Tasks
                |
                v
       Review Access Regularly
```

## Example of Least Privilege

Consider an organization with three employees who have different responsibilities.

| User | Job Role | Required Permissions |
|---|---|---|
| Employee | View company documents | Read |
| Developer | Develop and update applications | Read, Write, Execute |
| System Administrator | Manage system configuration | Administrative access |

Giving every employee administrator privileges would create unnecessary security risks.

Instead, each employee receives permissions based on their actual responsibilities.

## Where Is Least Privilege Applied?

- **User Accounts:** Standard users should not have unnecessary administrator privileges.
- **Operating Systems:** Processes should run with only the permissions they require.
- **Databases:** Applications should access only the necessary tables and operations.
- **Cloud Computing:** IAM policies should grant only required resource permissions.
- **Networks:** Users and devices should access only the network resources they need.
- **Applications:** Application components should have limited access to files, services, and sensitive data.

## Benefits of Least Privilege

1. **Reduced Attack Surface:** Limits the number of resources an account or process can access.
2. **Limited Damage:** Restricts the impact of compromised accounts and applications.
3. **Prevention of Privilege Abuse:** Reduces opportunities for unauthorized administrative actions.
4. **Improved Access Control:** Ensures permissions match actual responsibilities.
5. **Better Compliance:** Supports security policies and access-control requirements.

## Least Privilege and Privilege Escalation

**Privilege escalation** occurs when an attacker or user gains permissions beyond those originally assigned.

There are two main types:

| Type | Description | Example |
|---|---|---|
| Vertical Privilege Escalation | A user gains a higher level of privileges. | A standard user gains administrator access. |
| Horizontal Privilege Escalation | A user accesses another user's resources at the same privilege level. | One employee accesses another employee's private records. |

Least privilege helps reduce the opportunities and potential impact of privilege escalation.

## Best Practices

- Assign permissions according to job responsibilities.
- Use standard accounts for everyday activities.
- Avoid using administrator or root accounts unnecessarily.
- Apply Role-Based Access Control (RBAC).
- Review user permissions regularly.
- Remove unnecessary or outdated accounts.
- Use temporary and time-limited privileges when possible.
- Separate administrative and normal user accounts.
- Monitor privileged activities.
- Follow the principle of Just-in-Time (JIT) access for sensitive administrative tasks.

---


## Key Takeaway

The Principle of Least Privilege reduces security risks by ensuring that users, applications, and processes receive only the permissions necessary to perform their tasks. It limits unauthorized access and helps contain the damage caused by compromised accounts or systems.

---

**Category:** Security Fundamentals

**Topic:** Least Privilege Principle

**Focus:** Minimum Access, Permission Management, and Risk Reduction
