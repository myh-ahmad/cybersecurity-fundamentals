
# 07. Authentication

**Authentication** is a security process used to verify the identity of a user, device, application, or system before granting access to a resource.

Its primary objective is to establish that an entity is genuinely who or what it claims to be.

Authentication answers the question:

**"Who are you, and how can you prove it?"**

## 1. How Authentication Works

Authentication typically involves an entity providing credentials that are checked by an authentication system.

```text
          USER / ENTITY
                |
                v
       ┌─────────────────┐
       │ PROVIDE         │
       │ CREDENTIALS     │
       └────────┬────────┘
                |
                v
       ┌─────────────────┐
       │ AUTHENTICATION  │
       │ SYSTEM          │
       └────────┬────────┘
                |
          Verify Identity
                |
          ┌─────┴─────┐
          |           |
          v           v
     ┌────────┐  ┌────────┐
     │ VALID  │  │ INVALID│
     │        │  │        │
     └───┬────┘  └───┬────┘
         |           |
         v           v
    Identity      Access
    Verified      Rejected
```

## 2. Authentication Factors

Authentication factors are categories of evidence used to verify an identity.

There are three traditional authentication factors:

### 2.1 Something You Know

Information that only the legitimate user should know.

Examples:
- Passwords.
- PINs.
- Passphrases.
- Security questions.

### 2.2 Something You Have

A physical or digital object controlled by the user.

Examples:
- Hardware security keys.
- Smart cards.
- Authentication tokens.
- Registered mobile devices.

### 2.3 Something You Are

A physical or behavioral characteristic used to identify a person.

Examples:
- Fingerprints.
- Facial recognition.
- Iris recognition.
- Voice recognition.

### Authentication Factors Visualization

```text
              AUTHENTICATION
                     |
          ┌──────────┼──────────┐
          |          |          |
          v          v          v
      SOMETHING  SOMETHING  SOMETHING
       YOU KNOW   YOU HAVE   YOU ARE
          |          |          |
          v          v          v
       Password   Security   Fingerprint
       PIN        Key        Face ID
       Passphrase Smart Card Iris Scan
```

## 3. Types of Authentication

### 3.1 Password-Based Authentication

A user provides a username and password to verify their identity.

Example: Logging into an email account using a registered password.

### 3.2 Biometric Authentication

Uses physical or behavioral characteristics to verify identity.

Example: Unlocking a smartphone using fingerprint recognition.

### 3.3 Token-Based Authentication

Uses a physical or digital token to prove possession of an authorized credential.

Example: Using a hardware security key to authenticate to an online account.

### 3.4 Certificate-Based Authentication

Uses digital certificates and cryptographic mechanisms to establish the identity of users, devices, or systems.

Example: A device authenticating to an enterprise network using a client certificate.

### 3.5 Multi-Factor Authentication (MFA)

Requires two or more authentication factors from different categories.

Example:
- Something you know: Password.
- Something you have: Hardware security key.

## 4. Multi-Factor Authentication (MFA)

MFA provides an additional layer of protection by requiring multiple independent authentication factors.

```text
             USER LOGIN
                 |
                 v
          ┌─────────────┐
          │  PASSWORD   │
          │  KNOWLEDGE  │
          └──────┬──────┘
                 |
                 v
          ┌─────────────┐
          │ SECURITY KEY│
          │ POSSESSION  │
          └──────┬──────┘
                 |
                 v
          ┌─────────────┐
          │  VERIFY     │
          │  FACTORS    │
          └──────┬──────┘
                 |
                 v
          ┌─────────────┐
          │ AUTHENTICATED│
          │    USER     │
          └─────────────┘
```

**Important:** Using two passwords does not constitute MFA because both belong to the same authentication factor category.

## 5. Authentication vs Authorization

Authentication and authorization are related but different security processes.

| Authentication | Authorization |
|---|---|
| Verifies identity. | Determines access permissions. |
| Answers "Who are you?" | Answers "What can you do?" |
| Happens before access decisions. | Usually follows successful authentication. |
| Uses credentials and identity evidence. | Uses roles, policies, and permissions. |

**Example:**

When an employee logs into a company system:

1. Authentication verifies the employee's identity.
2. Authorization determines which files, applications, and operations the employee can access.

## 6. Authentication Protocols and Technologies

Several technologies and protocols support authentication:

| Technology | Purpose |
|---|---|
| Kerberos | Provides network authentication using tickets. |
| LDAP | Supports directory-based identity and authentication operations. |
| RADIUS | Provides centralized authentication, authorization, and accounting for network access. |
| SAML | Exchanges authentication and authorization information between identity providers and services. |
| OAuth 2.0 | Provides delegated authorization, not an authentication protocol by itself. |
| OpenID Connect (OIDC) | Adds an authentication layer on top of OAuth 2.0. |
| FIDO2 / WebAuthn | Supports phishing-resistant authentication using public-key cryptography. |

## 7. Threats to Authentication

Authentication systems can be targeted by different attacks:

- **Brute-Force Attacks:** Repeatedly attempting passwords until the correct one is found.
- **Credential Stuffing:** Using stolen username and password combinations from previous breaches.
- **Phishing:** Tricking users into revealing their credentials.
- **Password Spraying:** Trying a small number of common passwords against many accounts.
- **Session Hijacking:** Taking control of an authenticated session.
- **MFA Fatigue:** Overwhelming users with repeated authentication requests until they approve one.
- **SIM Swapping:** Taking control of a victim's phone number to intercept SMS-based verification codes.

## 8. Best Practices

To strengthen authentication security:

1. Use long, unique passwords or passphrases.
2. Enable MFA wherever possible.
3. Prefer phishing-resistant authentication, such as FIDO2 security keys or passkeys.
4. Store passwords using secure password hashing algorithms.
5. Implement account lockout or rate-limiting protections carefully.
6. Monitor suspicious authentication attempts.
7. Protect session tokens and authentication credentials.
8. Avoid relying on SMS as the only additional authentication factor for high-risk accounts.

## 9. Authentication in Security

Authentication is a fundamental security mechanism that supports access control and accountability.

```text
             USER / DEVICE
                   |
                   v
            AUTHENTICATION
                   |
                   v
          IDENTITY VERIFIED
                   |
                   v
             AUTHORIZATION
                   |
                   v
          ACCESS PERMISSIONS
                   |
                   v
             RESOURCE ACCESS
```

## Key Takeaway

Authentication verifies the identity of users, devices, and systems before access is granted. Strong authentication mechanisms, especially multi-factor and phishing-resistant authentication, help protect accounts and digital resources against unauthorized access.

---

**Category:** Security Fundamentals  
**Topic:** Authentication  
**Focus:** Identity Verification & Access Security
