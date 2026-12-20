
# 10. Non-Repudiation

## What Is Non-Repudiation?

**Non-repudiation** is a security principle that provides evidence to establish the origin, authenticity, and integrity of a digital action, message, or transaction.

It helps prevent a party from credibly denying an action they performed, such as sending a digitally signed document or approving an electronic transaction.

**In simple terms:** Non-repudiation helps prove who performed an action and provides evidence that the action occurred.

## How Non-Repudiation Works

Non-repudiation commonly uses cryptographic techniques, digital signatures, certificates, and protected records to establish trustworthy evidence.

```text
       Sender Creates Message
                |
                v
       Hash of the Message
                |
                v
   Hash Signed With Private Key
                |
                v
       Signed Message Sent
                |
                v
    Receiver Verifies Signature
                |
                v
   Evidence of Origin and Integrity
```

## Key Mechanisms of Non-Repudiation

| Mechanism | Description |
|---|---|
| Digital Signatures | Use cryptography to provide evidence of message origin and integrity. |
| Public Key Infrastructure (PKI) | Uses digital certificates and certificate authorities to associate public keys with identities. |
| Digital Certificates | Help verify the identity associated with a public key. |
| Cryptographic Hashing | Detects changes to messages or documents. |
| Timestamping | Provides evidence that data existed at a particular time. |
| Audit Trails | Record important activities and transactions. |
| Secure Logging | Protects recorded evidence from unauthorized modification. |

## Digital Signatures and Non-Repudiation

Digital signatures are one of the most important mechanisms used to support non-repudiation.

They use asymmetric cryptography:

- **Private Key:** Used by the signer to create a digital signature.
- **Public Key:** Used by the receiver to verify the signature.
- **Hash Function:** Produces a digest of the original message.

### Digital Signature Process

```text
              SENDER
                 |
                 v
          Original Message
                 |
                 v
           Hash Function
                 |
                 v
          Message Digest
                 |
                 v
     Sign Digest With Private Key
                 |
                 v
          Digital Signature
                 |
                 v
       Message + Signature
                 |
                 v
              RECEIVER
                 |
                 v
       Hash Received Message
                 |
                 v
      Verify Digital Signature
        Using Public Key
                 |
                 v
       Compare the Digests
                 |
          +------+------+
          |             |
       Match         No Match
          |             |
          v             v
   Verification     Verification
     Successful       Failed
```

**Important:** A valid digital signature supports evidence of integrity and possession or control of the signing key. Establishing the real-world identity of the signer also depends on trustworthy identity verification, certificate management, and private-key protection.

## Real-World Examples

- **Online Banking:** Digital records and authentication evidence help establish who authorized a transaction.
- **E-Commerce:** Electronic order confirmations and transaction records provide evidence of purchases.
- **Digital Contracts:** Digital signatures help establish who signed an electronic agreement.
- **Email Security:** Digitally signed emails help verify the sender's associated identity and message integrity.
- **Software Distribution:** Code-signing certificates help establish the publisher associated with signed software.

## Importance of Non-Repudiation

1. **Proof of Origin:** Provides evidence about who created or signed a message.
2. **Integrity Verification:** Helps detect unauthorized changes to signed data.
3. **Dispute Resolution:** Provides evidence when parties disagree about a transaction.
4. **Legal Evidence:** Properly collected and preserved digital evidence may support legal proceedings.
5. **Trust:** Improves confidence in digital transactions and communications.

## Digital Evidence and Chain of Custody

Non-repudiation depends on reliable evidence. If digital records can be altered, deleted, or manipulated, their reliability becomes questionable.

A **chain of custody** documents how digital evidence is collected, handled, transferred, stored, and examined.

### Evidence Handling Process

```text
       Evidence Identified
              |
              v
       Evidence Collected
              |
              v
       Hash Value Generated
              |
              v
      Evidence Documented
              |
              v
      Secure Evidence Storage
              |
              v
       Access and Transfers
          Recorded
              |
              v
       Evidence Examined
```

Important evidence-handling practices:

- Record the date, time, and source of collected evidence.
- Calculate cryptographic hashes to check integrity.
- Document every person who handles the evidence.
- Maintain secure and access-controlled storage.
- Record every transfer or examination.
- Preserve original evidence whenever possible.

## Non-Repudiation vs. Accountability

These principles are closely related but serve different purposes.

| Accountability | Non-Repudiation |
|---|---|
| Tracks actions performed by users. | Provides evidence supporting the origin and integrity of an action or message. |
| Relies on identity, logging, and monitoring. | Relies on digital signatures, certificates, timestamps, and protected records. |
| Helps identify responsible users. | Helps prevent credible denial of certain actions. |
| Example: Recording which administrator deleted a file. | Example: Verifying a digitally signed electronic contract. |

## Threats and Limitations

Non-repudiation mechanisms can become unreliable when their supporting systems are compromised.

- **Private Key Theft:** An attacker may sign data using a stolen private key.
- **Certificate Compromise:** A compromised or improperly issued certificate can undermine identity verification.
- **Log Tampering:** Attackers may modify or delete records to hide activities.
- **Clock Manipulation:** Incorrect system time can weaken timestamp evidence.
- **Weak Identity Verification:** A digital certificate may not reliably identify the real person if identity verification was inadequate.
- **Shared Accounts:** Multiple users sharing one identity make it difficult to establish individual responsibility.

## Best Practices

- Protect private keys using secure key storage.
- Use trusted certificate authorities and validate certificates.
- Implement multi-factor authentication for sensitive operations.
- Use reliable timestamping services where appropriate.
- Protect audit logs against unauthorized changes.
- Maintain a documented chain of custody for digital evidence.
- Revoke compromised or invalid certificates.
- Regularly review cryptographic and access-control policies.

## Key Takeaway

Non-repudiation provides reliable evidence that helps establish the origin and integrity of digital actions, messages, and transactions. Digital signatures, certificates, timestamps, and protected audit records are important mechanisms for supporting trust and accountability in digital environments.


---

**Category:** Security Fundamentals

**Topic:** Non-Repudiation

**Focus:** Evidence, Verification, and Proof of Origin
