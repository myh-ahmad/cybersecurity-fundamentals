
# 03. Computer Viruses

## What Is a Computer Virus?

A **computer virus** is a type of malware that attaches itself to a legitimate file, program, or document and replicates when the infected host is executed.

A virus can modify files, corrupt data, disrupt system operations, or deliver additional malicious code. Viruses generally require some form of user interaction or execution of their infected host to spread.

**In simple terms:** A computer virus attaches itself to another file or program and spreads when that infected host runs.

## How a Computer Virus Works

A typical virus infection involves several stages:

```text
       Infected File Received
                |
                v
       User Opens the File
                |
                v
       Virus Code Executes
                |
                v
       Virus Replicates
                |
                v
       Other Files Infected
                |
                v
       Malicious Activity
```

The exact behavior depends on the virus type. Not every virus follows the same infection process.

## Main Components of a Computer Virus

| Component | Description |
|---|---|
| Infection Mechanism | Allows the virus to attach itself to files or programs. |
| Replication Mechanism | Enables the virus to create additional infected copies. |
| Trigger | Determines when the virus activates or performs a specific action. |
| Payload | Contains the malicious actions performed by the virus. |

## Types of Computer Viruses

Computer viruses can be classified according to how they infect systems and behave.

| Virus Type | Description |
|---|---|
| File Infector Virus | Attaches itself to executable files and activates when they run. |
| Boot Sector Virus | Infects boot-related areas of storage devices. |
| Macro Virus | Uses macro functionality in documents to infect files. |
| Multipartite Virus | Infects multiple areas, such as executable files and boot sectors. |
| Resident Virus | Remains active in system memory and may infect files as they are accessed. |
| Direct Action Virus | Executes when an infected file runs and performs its infection activity without remaining resident in memory. |
| Polymorphic Virus | Changes parts of its code or appearance to make detection more difficult. |
| Metamorphic Virus | Rewrites its own code while preserving its malicious functionality. |

## Common Virus Infection Methods

Viruses can spread through different methods, including:

1. **Infected Executable Files:** Running a compromised program can activate a virus.
2. **Email Attachments:** Infected documents or files may spread through email.
3. **Macro-Enabled Documents:** Malicious macros can execute harmful code when enabled.
4. **Removable Storage:** Infected files can spread through USB drives and other storage devices.
5. **File Sharing:** Infected files may spread through shared folders and downloaded content.
6. **Compromised Software:** Software packages may contain infected executable files.

## Virus vs. Worm vs. Trojan

These are different types of malware, even though their behavior can sometimes overlap.

| Feature | Virus | Worm | Trojan |
|---|---|---|---|
| Replication | Attaches to host files or programs. | Self-replicates. | Does not inherently self-replicate. |
| Host File Required | Generally yes. | No. | No. |
| User Interaction | Often requires execution of an infected host. | Can spread automatically. | Commonly relies on users executing deceptive software. |
| Main Behavior | Infects files and replicates. | Spreads across systems and networks. | Disguises malicious functionality as legitimate software. |

## Effects of Computer Viruses

A computer virus may cause several security problems:

- **File Corruption:** Modifies or damages important files.
- **Data Loss:** Deletes or destroys information.
- **System Instability:** Causes applications or operating systems to malfunction.
- **Performance Issues:** Consumes system resources.
- **Unauthorized Changes:** Modifies system settings or files.
- **Additional Malware Infection:** May help introduce other malicious components.

## Virus Detection and Prevention

### Detection

Security teams use different methods to identify virus infections:

- Antivirus scanning.
- Signature-based detection.
- Heuristic analysis.
- Behavioral monitoring.
- File integrity monitoring.
- Endpoint Detection and Response (EDR).

### Prevention

- Keep operating systems and applications updated.
- Use reputable antivirus or endpoint protection.
- Avoid downloading files from untrusted sources.
- Scan removable storage devices.
- Disable unnecessary macros.
- Avoid opening suspicious email attachments.
- Use standard user accounts for everyday activities.
- Maintain regular backups.

## Key Takeaway

A computer virus is malware that attaches itself to legitimate files or programs and replicates when its infected host executes. It can damage files, compromise systems, and disrupt normal operations.

Understanding virus infection methods, types, and behavior helps security professionals identify, prevent, and respond to malware infections.

---

**Category:** Cybersecurity Fundamentals

**Topic:** Computer Viruses

**Focus:** File Infection, Replication, and Malicious Payloads
