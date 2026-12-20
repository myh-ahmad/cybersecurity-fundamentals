
# 08. Authorization

**Authorization** is the security process of determining what an authenticated user, device, or application is allowed to access or perform within a system.

It ensures that entities can only access resources and perform actions permitted by their assigned permissions.

Authorization answers the question:

**"What are you allowed to do?"**

## 1. How Authorization Works

Authorization generally takes place after authentication.

```text
          USER / ENTITY
                |
                v
        ┌───────────────┐
        │ AUTHENTICATION│
        └───────┬───────┘
                |
                v
         Identity Verified
                |
                v
        ┌───────────────┐
        │ AUTHORIZATION │
        └───────┬───────┘
                |
          Check Permissions
                |
          ┌─────┴─────┐
          |           |
          v           v
    ┌──────────┐ ┌──────────┐
    │  ALLOW   │ │   DENY   │
    └────┬─────┘ └────┬─────┘
         |            |
         v            v
    Access Granted  Access Rejected
```

## 2. Access Control Models

Access control models define how permissions are assigned and enforced.

### 2.1 Discretionary Access Control (DAC)

The resource owner decides who can access a resource and what permissions they receive.

**Example:** A Linux file owner grants another user permission to read a file.

### 2.2 Mandatory Access Control (MAC)

Access is controlled through centrally defined security policies and classifications. Individual users cannot freely change these access decisions.

**Example:** A military system restricts access according to security classifications and user clearance levels.

### 2.3 Role-Based Access Control (RBAC)

Permissions are assigned to roles, and users receive permissions through their assigned roles.

**Example:**

| Role | Permissions |
|---|---|
| Administrator | Manage users and system settings. |
| Manager | Access management reports. |
| Employee | Access assigned work resources. |
| Guest | Access limited resources. |

### 2.4 Attribute-Based Access Control (ABAC)

Access decisions are based on attributes associated with the user, resource, action, and environment.

**Example:** An employee can access a confidential document only when:
- Their department is Finance.
- Their security clearance is sufficient.
- They are using an approved device.

## 3. Authorization vs Authentication

| Authentication | Authorization |
|---|---|
| Verifies identity. | Determines permissions. |
| Answers "Who are you?" | Answers "What can you do?" |
| Uses passwords, biometrics, and security keys. | Uses roles, policies, and access rules. |
| Establishes identity. | Controls access to resources. |

**Example:** Logging into a company's system verifies your identity through authentication. Authorization determines whether you can view, edit, or delete company records.

## 4. Authorization Permissions

Common permissions include:

| Permission | Description |
|---|---|
| Read | View or retrieve information. |
| Write | Create or modify information. |
| Execute | Run a program or file. |
| Delete | Remove information or resources. |
| Modify | Change resource settings or contents. |
| Administer | Manage users, permissions, or system configurations. |

## 5. Security Principles in Authorization

Effective authorization should follow these principles:

- **Least Privilege:** Give users only the permissions required for their responsibilities.
- **Need to Know:** Allow access to information only when it is necessary for a legitimate purpose.
- **Separation of Duties:** Divide sensitive responsibilities among multiple individuals to reduce misuse and fraud.
- **Default Deny:** Deny access unless it is explicitly permitted by a policy.
- **Regular Access Reviews:** Review and remove unnecessary permissions.

## 6. Practical Example: Linux File Permissions

Linux uses file permissions to control who can read, write, and execute files.

```bash
# Create a test file
touch confidential.txt

# Display file permissions
ls -l confidential.txt

# Give the owner read and write permissions
chmod 600 confidential.txt

# Display updated permissions
ls -l confidential.txt

# Change file ownership
sudo chown labuser confidential.txt
```

Example permission output:

```text
-rw------- 1 ahmad ahmad 0 Dec 20 confidential.txt
```

Permission breakdown:

```text
       - rw- --- ---
         |   |   |
         |   |   └── Others
         |   └────── Group
         └────────── Owner

       r = Read
       w = Write
       x = Execute
```

With `600`, only the file owner has read and write permissions. The group and other users have no permissions.

## 7. Common Authorization Vulnerabilities

Poor authorization implementation can lead to:

- **Broken Access Control:** Security restrictions are missing or incorrectly enforced.
- **Privilege Escalation:** A user gains permissions beyond their intended privileges.
- **IDOR:** Insecure Direct Object Reference, where users access another user's resources by manipulating object identifiers without proper authorization checks.
- **Excessive Permissions:** Users receive more access than necessary.
- **Missing Authorization Checks:** Applications fail to verify permissions before performing sensitive actions.

## Key Takeaway

Authorization controls what authenticated users and systems are allowed to access or perform. Access control models, least privilege, default-deny policies, and regular permission reviews help prevent unauthorized resource access.

---

**Category:** Security Fundamentals  
**Topic:** Authorization  
**Focus:** Access Control & Permission Management
