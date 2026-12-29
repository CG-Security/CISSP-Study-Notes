# Domain 5: Identity and Access Management (IAM)

[Previous: Communication and Network Security](04-communication-and-network-security.md) | [Home](../README.md) | [Next: Security Assessment and Testing](06-security-assessment-and-testing.md)

**Contents:** [Access control steps](#access-control-steps) · [Authentication factors](#authentication-factors) · [Biometrics](#biometrics) · [Passwords and tokens](#passwords-and-tokens) · [Access control models](#access-control-models) · [Access control principles](#access-control-principles) · [Single sign-on and federation](#single-sign-on-and-federation) · [Kerberos](#kerberos) · [AAA protocols](#aaa-protocols) · [Directory services](#directory-services) · [Identity life cycle](#identity-life-cycle) · [Access control attacks](#access-control-attacks)

---

## Access control steps

| Step | Question |
|---|---|
| **Identification** | Who do you claim to be? *Example: a username* |
| **Authentication** | Can you prove it? *Example: a password* |
| **Authorization** | What are you allowed to do? |
| **Accounting / auditing** | What did you do? |

Unique identification, authentication, and auditing together provide **accountability**.

**Permissions, rights, and privileges**

- **Permission:** Access granted to an object, such as read.
- **Right:** Ability to perform an action, such as changing the system time.
- **Privilege:** Rights and permissions combined.
- **Entitlement:** The level of privileges granted to a user.

## Authentication factors

| Type | Factor | Examples |
|---|---|---|
| **Type 1** | Something you know | Password, PIN |
| **Type 2** | Something you have | Smart card, token, phone |
| **Type 3** | Something you are | Fingerprint, iris |

**Multifactor authentication (MFA)** requires two or more *different* types. A password and a PIN are both Type 1, so they do not count as MFA.

**Mutual authentication:** Both sides prove their identity. Protects clients from rogue servers.

## Biometrics

| Error | Also called | Meaning |
|---|---|---|
| **Type 1** | False rejection rate (FRR) | A valid user is rejected |
| **Type 2** | False acceptance rate (FAR) | An invalid user is accepted. The more serious error |

The **crossover error rate (CER)** is where FRR and FAR are equal. Lower is more accurate.

| Method | Measures |
|---|---|
| **Fingerprint** | Minutiae: ridge endings and bifurcations |
| **Iris** | Colored part of the eye. Very accurate and stable over time |
| **Retina** | Blood vessels at the back of the eye. Very accurate, but intrusive and can reveal health conditions |
| **Facial** | Bone structure and spacing of features |
| **Palm** | Creases, ridges, and grooves |
| **Hand geometry** | Size and shape of the hand and fingers |
| **Voice** | Speech patterns |
| **Signature dynamics** | Speed, pressure, and timing of a signature |
| **Keystroke dynamics** | Typing rhythm |

- **Enrollment:** One-time process of recording a user's biometric data.
- **Throughput:** How quickly the system can authenticate users.

## Passwords and tokens

- **Passphrase:** A long string of words. Easier to remember and harder to crack.
- **Cognitive password:** Fact or opinion-based question, such as a first pet's name. Weak.
- **One-time password (OTP):** Used once.
- **Synchronous token:** Time-based. Generates a new code at fixed intervals.
- **Asynchronous token:** Uses a challenge and response, or a counter.
- **Smart card:** Has a chip that can perform calculations and hold private keys.
- **Memory card:** Only stores data, for example on a magnetic stripe.
- **Passkeys (FIDO2):** Public key credentials tied to a device or account. Resistant to phishing.
- **Minimum password age:** Stops users from cycling straight back to an old password.
- **Credential management system:** Stores credentials securely.

Current NIST guidance (SP 800-63B) favors long passwords, screening against breached passwords, and changing them only when there is evidence of compromise, not on a schedule.

**Linux files:** `/etc/passwd` holds account information and is readable by all users. `/etc/shadow` holds password hashes and is readable only by root.

## Access control models

| Model | Who or what decides | Example |
|---|---|---|
| **Discretionary (DAC)** | The object's owner | NTFS permissions |
| **Mandatory (MAC)** | The system, by comparing labels and clearances | Military classification |
| **Role-based (RBAC)** | Job role | Help desk group |
| **Rule-based** | Global rules that apply to everyone | Firewall rules |
| **Attribute-based (ABAC)** | Attributes of the user, object, action, and environment | Allow only managed devices during work hours |
| **Risk-based** | Current risk level | Ask for MFA from a new location |

- **Nondiscretionary access control:** Any model where a central authority decides instead of the owner. All of the above except DAC.
- MAC uses **labels**. RBAC uses **roles**.
- ABAC is the most flexible and detailed, but also the hardest to implement. **XACML** is a standard language for ABAC policies.

**How permissions are recorded**

| Structure | Focus |
|---|---|
| **Access control matrix** | Table of all subjects, objects, and rights |
| **Access control list (ACL)** | One **object**, and who can access it (a column) |
| **Capability table** | One **subject**, and what it can access (a row) |

## Access control principles

- **Need to know:** Access only to the *information* required for a task, even with the right clearance.
- **Least privilege:** Only the *access and rights* required for the job. Includes the ability to take actions.
- **Separation of duties (SoD):** No single person controls a critical process. Fraud requires collusion.
- **Dual control:** Two or more people must act together on one task.
- **Compartmentalization:** Isolates groups from each other based on the information they need.

*Example of SoD: the person who prepares a paycheck should not also approve it.*

Job rotation and mandatory vacation are in [Domain 7](07-security-operations.md#operations-principles).

## Single sign-on and federation

**Single sign-on (SSO):** Log in once to reach many systems. **Federated identity management (FIM)** extends SSO across organizations.

| Standard | Purpose |
|---|---|
| **SAML** | XML-based exchange of authentication and authorization data. Common for enterprise web SSO |
| **OAuth 2.0** | **Authorization.** Gives an app limited access without sharing a password |
| **OpenID Connect (OIDC)** | **Authentication**, built on OAuth 2.0 |
| **SPML** | XML-based provisioning of accounts. Replaced in practice by SCIM |
| **XACML** | Defines access control policies |

**SAML roles:** Principal (user), identity provider (IdP), and service provider (SP).

**SAML components**

- **Assertions:** Statements about authentication, attributes, and authorization.
- **Protocols:** How requests and responses are made.
- **Bindings:** How SAML maps onto protocols such as HTTP.
- **Profiles:** How it all combines for a specific use case.

**SESAME:** European alternative to Kerberos that supports asymmetric cryptography.

**WS-SecureConversation:** Creates a shared security context so web services can exchange messages faster.

## Kerberos

An SSO authentication protocol from MIT that uses tickets and symmetric cryptography. Users prove who they are without sending a password over the network. Windows Active Directory uses it.

| Component | Role |
|---|---|
| **Key distribution center (KDC)** | Trusted third party. Runs the AS and TGS, and holds all secret keys |
| **Authentication server (AS)** | Verifies the user and issues a ticket-granting ticket (TGT) |
| **Ticket-granting server (TGS)** | Issues service tickets in exchange for a TGT |
| **Principal** | A user, service, or host |
| **Realm** | The administrative domain that Kerberos covers |

**Process**

1. The user logs in, and the client contacts the AS.
2. The AS verifies the user and returns a TGT, along with a session key encrypted with a key derived from the user's password.
3. The client decrypts the session key. The password never crosses the network.
4. The client sends the TGT to the TGS and requests access to a service.
5. The TGS returns a service ticket.
6. The client presents the ticket to the service.

**Weaknesses**

- The KDC is a single point of failure and a high-value target.
- Clocks must be synchronized, because tickets carry timestamps.
- Replay attacks are limited by timestamps and short ticket lifetimes.

## AAA protocols

| | RADIUS | TACACS+ | Diameter |
|---|---|---|---|
| **Transport** | UDP | TCP 49 | TCP or SCTP |
| **Encrypts** | Password only | Entire payload | Uses TLS or IPsec |
| **Typical use** | Network and Wi-Fi access | Administering network devices | 4G and mobile networks |
| **Notes** | Combines authentication and authorization | Separates all three functions. From Cisco | Successor to RADIUS, not backward compatible |

## Directory services

- **Directory service:** Central database of users, groups, and resources.
- **LDAP:** Protocol for querying directories, loosely based on X.500. Protect it with TLS.
- **SASL:** Adds authentication methods to LDAP and other protocols.
- **X.500:** ITU-T directory standards. Uses distinguished names (DN), relative distinguished names (RDN), and organizational units (OU).
- **X.400:** Older ITU-T messaging standard, replaced in practice by SMTP.
- **Domain controller:** Checks credentials in Microsoft Active Directory.

## Identity life cycle

- **Provisioning:** Creating accounts and assigning permissions.
- **Access review:** Regularly confirming that access is still needed.
- **User entitlement audit:** Checks for excessive privileges, especially on privileged accounts.
- **Deprovisioning:** Removing access promptly when someone leaves or changes role.
- **Privilege creep:** Access that builds up as people change jobs.
- **Service account:** Used by an application rather than a person.

## Access control attacks

- **Access aggregation:** Combining nonsensitive information to learn something sensitive.
- **Brute force, dictionary, and rainbow table:** See [Domain 3](03-security-architecture-and-engineering.md#cryptographic-attacks).
- **Side-channel attacks on smart cards:** Passive attacks that observe power use or timing.
- **Clipping level:** Threshold of errors, such as failed logins, before the system logs, alerts, or locks an account.

---

[Previous: Communication and Network Security](04-communication-and-network-security.md) | [Home](../README.md) | [Next: Security Assessment and Testing](06-security-assessment-and-testing.md)
