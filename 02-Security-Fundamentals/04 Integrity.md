
# 04. Integrity

**Integrity** is a fundamental principle of information security that ensures information remains accurate, complete, consistent, and protected against unauthorized modification or destruction.

Its primary objective is to ensure that data remains trustworthy throughout its lifecycle.

## 1. How Integrity Works

Integrity ensures that information is modified only through authorized processes and that unauthorized changes can be detected.

```text
              DATA INTEGRITY
                    |
                    v
          ┌───────────────────┐
          │    ORIGINAL DATA  │
          └─────────┬─────────┘
                    |
              Modification
                    |
          ┌─────────┴─────────┐
          |                   |
          v                   v
   ┌─────────────┐     ┌─────────────┐
   │ AUTHORIZED  │     │ UNAUTHORIZED│
   │   CHANGE    │     │   CHANGE    │
   └──────┬──────┘     └──────┬──────┘
          |                   |
          v                   v
   Validated and         Detected or
   approved update       prevented
```

## 2. Examples of Integrity

Integrity is important in many real-world environments:

- **Banking:** Ensuring account balances and transaction records are not modified without authorization.
- **Healthcare:** Maintaining accurate patient records and medical histories.
- **Education:** Protecting examination results and student academic records from unauthorized changes.
- **Software Distribution:** Ensuring downloaded software has not been modified or tampered with.
- **Organizations:** Maintaining accurate financial reports, business records, and databases.

## 3. Security Controls for Integrity

Organizations use different security controls to maintain data integrity.

| Security Control | Purpose |
|---|---|
| Hashing | Produces a digest that can help detect changes in data. |
| Digital Signatures | Help verify data origin and detect unauthorized modifications. |
| Access Control | Restricts who can modify information. |
| File Permissions | Control which users can read, write, or execute files. |
| Version Control | Tracks changes and helps restore previous versions. |
| Audit Logs | Record activities to support investigation and accountability. |
| Input Validation | Prevents invalid or unexpected data from entering systems. |
| Backups | Help recover information after accidental or malicious changes. |

## 4. Integrity Through Hashing

Hashing is a technique that transforms input data into a fixed-length digest using a hash function.

Even a small change in the original data should produce a different digest when using a suitable cryptographic hash function.

```text
       ORIGINAL FILE
             |
             v
      ┌──────────────┐
      │  SHA-256     │
      │ HASH FUNCTION│
      └──────┬───────┘
             |
             v
      ORIGINAL HASH
             |
             |
       FILE MODIFIED
             |
             v
      ┌──────────────┐
      │  SHA-256     │
      │ HASH FUNCTION│
      └──────┬───────┘
             |
             v
       NEW HASH
             |
             v
      ┌─────────────────┐
      │ COMPARE DIGESTS │
      └────────┬────────┘
               |
         ┌─────┴─────┐
         |           |
         v           v
      MATCH       NO MATCH
         |           |
         v           v
   No change     Data changed
   detected      or different
```

**Important:** A matching hash provides evidence that the compared data is identical, assuming a secure hash function and trustworthy reference digest. It does not independently prove who created the file or whether the original file was trustworthy.

## 5. Threats to Integrity

Several security threats can compromise data integrity:

- **Unauthorized Modification:** Changing information without permission.
- **Malware:** Malicious software that alters or damages files and system data.
- **SQL Injection:** Exploiting vulnerable applications to manipulate database records.
- **Man-in-the-Middle Attacks:** Intercepting and modifying communications between parties.
- **Insider Threats:** Trusted individuals intentionally or accidentally modifying important information.
- **Human Error:** Accidental deletion, incorrect data entry, or unintended changes.
- **File Tampering:** Modifying software, documents, or configuration files without authorization.

## 6. Best Practices

To maintain information integrity:

1. Use cryptographic hash functions such as SHA-256 to verify files.
2. Apply access controls and the principle of least privilege.
3. Use digital signatures to verify authenticity and detect modifications.
4. Enable audit logging for important activities.
5. Validate input before processing or storing data.
6. Maintain regular backups and test recovery procedures.
7. Use version control to track changes.
8. Monitor critical files and databases for unauthorized modifications.

## 7. Integrity in the CIA Triad

Integrity is one of the three core objectives of the CIA Triad.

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
    └──────────┘ └────┬─────┘ └──────────┘
                      |
                      v
               Protect data from
               unauthorized changes
```

## Key Takeaway

Integrity ensures that information remains accurate, complete, and trustworthy. Hashing, digital signatures, access controls, validation, and audit logging help organizations prevent or detect unauthorized modifications.

---

**Category:** Security Fundamentals  
**Parent Topic:** CIA Triad  
**Principle:** Integrity
