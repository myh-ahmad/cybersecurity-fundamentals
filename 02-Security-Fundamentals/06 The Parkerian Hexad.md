
# 06. The Parkerian Hexad

The **Parkerian Hexad** is an information security model developed by Donn B. Parker. It expands the traditional CIA Triad by introducing three additional security principles: Possession or Control, Authenticity, and Utility.

While the CIA Triad focuses on three fundamental security objectives, the Parkerian Hexad provides a broader perspective on protecting information and digital assets.

## 1. The Six Security Principles

The Parkerian Hexad consists of six principles:

| Principle | Description |
|---|---|
| Confidentiality | Prevents unauthorized disclosure of information. |
| Integrity | Protects information against unauthorized modification. |
| Availability | Ensures information and systems remain accessible. |
| Possession or Control | Protects ownership and control over information and assets. |
| Authenticity | Ensures information, identities, and sources are genuine. |
| Utility | Ensures information is useful and available in a meaningful form. |

## 2. The Three Additional Principles

### 2.1 Possession or Control

**Possession or Control** refers to maintaining control over information or an asset, regardless of whether its contents have been disclosed or modified.

An organization can lose control of information even when the information itself remains confidential and unchanged.

**Example:**

An employee loses a USB drive containing encrypted company documents.

- The organization has lost physical possession of the USB drive.
- Encryption may still protect the confidentiality of its contents.
- The organization has nevertheless lost direct control over the physical asset.

**Security Measures:**
- Physical security controls.
- Device management.
- Encryption.
- Asset tracking.
- Remote device wiping.

### 2.2 Authenticity

**Authenticity** ensures that information, identities, communications, and their sources are genuine and can be trusted as what they claim to be.

It helps establish whether something is legitimate rather than forged or impersonated.

**Example:**

A user receives an email that appears to come from their bank. Email authentication mechanisms and digital signatures can help verify the message's origin and detect certain forms of impersonation or tampering.

**Security Measures:**
- Digital signatures.
- Digital certificates.
- Certificate Authorities (CAs).
- Authentication mechanisms.
- Secure communication protocols.

### 2.3 Utility

**Utility** refers to the usefulness of information. Information must exist in a form that can be accessed, interpreted, and used for its intended purpose.

Information may be confidential, intact, and available but still be useless if it cannot be interpreted or processed.

**Example:**

An organization has a database containing encrypted financial records, but the decryption key has been permanently lost.

- The information still exists.
- Its integrity may remain intact.
- The organization cannot interpret or use the information.

This represents a loss of utility.

**Security Measures:**
- Secure key management.
- Compatible file formats.
- Data recovery procedures.
- Proper data documentation.
- Regular testing of backup restoration.

## 3. Parkerian Hexad Visualization

```text
                 PARKERIAN HEXAD
                        |
          ┌─────────────┴─────────────┐
          |                           |
          v                           v
    ┌───────────────┐          ┌───────────────┐
    │   CIA TRIAD   │          │  THREE EXTRA  │
    │               │          │   PRINCIPLES  │
    └───────┬───────┘          └───────┬───────┘
            |                          |
      ┌─────┼─────┐              ┌─────┼─────┐
      |     |     |              |     |     |
      v     v     v              v     v     v
    CONF. INTEG. AVAIL.        POSS. AUTH. UTILITY
      |     |     |              |     |     |
      v     v     v              v     v     v
    Protect Maintain Ensure    Control Verify Useful
    secrecy accuracy access    ownership source data
```

## 4. CIA Triad vs Parkerian Hexad

| CIA Triad | Parkerian Hexad |
|---|---|
| Contains three principles. | Contains six principles. |
| Focuses on confidentiality, integrity, and availability. | Adds possession or control, authenticity, and utility. |
| Provides three fundamental security objectives. | Provides a broader information security model. |
| Commonly used as a foundational security framework. | Offers additional perspectives for analyzing information security. |

## 5. Why the Parkerian Hexad Matters

The Parkerian Hexad helps security professionals:

- Identify security concerns beyond the traditional CIA Triad.
- Understand the difference between losing information and losing control over it.
- Evaluate the authenticity and usefulness of information.
- Develop broader security requirements.
- Analyze information security incidents from additional perspectives.

## Key Takeaway

The Parkerian Hexad expands the CIA Triad by introducing Possession or Control, Authenticity, and Utility. These additional principles help explain security situations that the traditional CIA Triad may not fully describe.

---

**Category:** Security Fundamentals  
**Topic:** Parkerian Hexad  
**Focus:** Expanded Information Security Model
