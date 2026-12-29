# Domain 3: Security Architecture and Engineering

[Previous: Asset Security](02-asset-security.md) | [Home](../README.md) | [Next: Communication and Network Security](04-communication-and-network-security.md)

**Contents:** [Secure design principles](#secure-design-principles) · [Security models](#security-models) · [Trusted computing base](#trusted-computing-base) · [Evaluation criteria](#evaluation-criteria) · [Security modes](#security-modes) · [Architecture frameworks](#architecture-frameworks) · [Hardware and operating systems](#hardware-and-operating-systems) · [Computing platforms](#computing-platforms) · [Cryptography](#cryptography) · [Cryptographic attacks](#cryptographic-attacks) · [Covert channels and emanations](#covert-channels-and-emanations) · [Physical security](#physical-security)

---

## Secure design principles

- **Secure defaults:** The default configuration is restrictive.
- **Fail securely:** Components deny access when they fail.
- **Keep it simple (KISS):** Complexity adds vulnerabilities.
- **Trust but verify:** The older approach of authenticating once and then trusting the internal network.
- **Zero trust:** The modern replacement. Never trust, always verify, and authorize every request regardless of location.
- **Separation of privilege:** Requires more than one condition or role for sensitive operations.
- **Defense in depth, least privilege, and separation of duties** also apply to design.

**Failure modes**

| Mode | Behavior | Example |
|---|---|---|
| **Fail-open** | Allows access on failure | Firewall that passes all traffic |
| **Fail-secure / fail-closed** | Blocks access on failure | Firewall that blocks all traffic; vault that locks |
| **Fail-safe** | Protects people first | Doors that unlock during a fire |
| **Fail-soft** | Keeps running with reduced capability | System that shuts down noncritical functions |

**Privacy by Design principles**

1. Prevent privacy problems before they happen
2. Protect privacy without the user having to act
3. Build privacy into the design itself
4. Avoid trading privacy against other goals
5. Protect data from collection to destruction
6. Be open about practices so they can be checked
7. Put the user's interests first

**Controlling processes (supports CIA)**

- **Confinement:** Limits which memory and resources a process can read or write.
- **Bounds:** The memory limits a process cannot exceed.
- **Isolation:** How a process runs when its bounds are enforced.
- **Abstraction:** Hides complexity behind a simple interface.
- **Layering:** Separates security realms and limits communication between them.
- **Data hiding:** Prevents data at one level from being visible at another.

## Security models

| Model | Goal | Key idea |
|---|---|---|
| **Bell-LaPadula** | Confidentiality | No read up, no write down |
| **Biba** | Integrity | No read down, no write up |
| **Clark-Wilson** | Integrity | Subjects reach objects only through programs (access triple) |
| **Brewer-Nash (Chinese Wall)** | Confidentiality | Access changes dynamically to prevent conflicts of interest |
| **Lipner** | Both | Combines Bell-LaPadula and Biba |
| **Graham-Denning** | Access rights | Eight rules for creating, deleting, and granting access |
| **Harrison-Ruzzo-Ullman** | Access rights | Extends Graham-Denning with a finite set of commands for changing rights |
| **Take-Grant** | Access rights | Directed graph. Rules: take, grant, create, remove |
| **Goguen-Meseguer** | Integrity | Foundation of noninterference |
| **Sutherland** | Integrity | Prevents interference by defining allowed states |

**Bell-LaPadula and Biba rules**

| Rule | Bell-LaPadula (confidentiality) | Biba (integrity) |
|---|---|---|
| **Simple property** (read) | No read up | No read down |
| **Star (\*) property** (write) | No write down | No write up |
| **Third rule** | Strong star: read and write only at your own level | Invocation: cannot invoke a subject at a higher integrity level |

*Tip: "Simple" is about reading. "Star" is about writing. Biba is the reverse of Bell-LaPadula.*

**Clark-Wilson** has three goals:

1. Prevent unauthorized subjects from making changes. (Biba covers only this one.)
2. Prevent authorized subjects from making improper changes.
3. Maintain internal and external consistency.

It relies on well-formed transactions and separation of duties. Its parts are constrained data items (CDI), unconstrained data items (UDI), transformation procedures (TP), and integrity verification procedures (IVP).

**Graham-Denning rules:** Securely create an object, create a subject, delete an object, delete a subject, and provide the read, grant, delete, and transfer access rights.

**Underlying concepts**

- **State machine model:** The system is secure in every state, including startup and every transition. Bell-LaPadula and Biba build on it.
- **Information flow model:** Controls how information moves between levels. Bell-LaPadula and Biba are both examples. Helps identify covert channels.
- **Noninterference model:** Actions at a higher level must not be noticeable at a lower level. Helps prevent covert channels.
- **Lattice-based model:** Defines upper and lower bounds of access for each pairing of subject and object.
- **Matrix model:** A table of subjects, objects, and rights. Rows are capability lists, and columns are access control lists.

**Composition theories**

- **Cascading:** One system's output is the next system's input.
- **Feedback:** Two systems provide input to each other.
- **Hookup:** A system sends its output to another system and to external entities.

## Trusted computing base

- **Trusted computing base (TCB):** All hardware, firmware, and software that enforce the security policy.
- **Security perimeter:** The boundary between the TCB and the rest of the system. Trusted paths cross it.
- **Reference monitor:** The *concept* that every access by a subject to an object must be checked.
- **Security kernel:** The *implementation* of the reference monitor. It must be:
  - **Complete:** Impossible to bypass.
  - **Isolated:** Tamper-proof.
  - **Verifiable:** Small enough to be tested and proven.
- **Trusted system:** Meets its intended security requirements through policy, mechanism, and assurance.
- **Subject:** Active entity requesting access, such as a user or process.
- **Object:** Passive entity being accessed, such as a file.
- **Security domain:** Subjects and objects that share the same security policy.

**Trusted Platform Module (TPM):** A secure cryptoprocessor on the motherboard. The **endorsement key** is permanent and set at manufacture. The **storage root key** is created when someone takes ownership.

**Hardware security module (HSM):** A dedicated device that generates, stores, and manages keys.

## Evaluation criteria

- **TCSEC (Orange Book):** US DoD. Confidentiality only, for standalone systems. Based on Bell-LaPadula.
- **ITSEC:** European. Rates functionality (F) and assurance (E) separately, and adds integrity and availability.
- **Common Criteria (ISO/IEC 15408):** International standard that replaced both.

**Common Criteria terms**

- **Protection profile (PP):** The customer's security requirements for a type of product.
- **Target of evaluation (TOE):** The product being tested.
- **Security target (ST):** The vendor's claims about the product's security.
- **Evaluation assurance level (EAL):** How rigorously the product was tested. A higher EAL means more assurance, not automatically more security.

| TCSEC | ITSEC | EAL | EAL meaning | TCSEC meaning |
|---|---|---|---|---|
| D | F-D+E0 | EAL0, EAL1 | Functionally tested (EAL1) | Minimal protection |
| C1 | F-C1+E1 | EAL2 | Structurally tested | Discretionary protection |
| C2 | F-C2+E2 | EAL3 | Methodically tested and checked | Controlled access |
| B1 | F-B1+E3 | EAL4 | Methodically designed, tested, and reviewed | Labeled security |
| B2 | F-B2+E4 | EAL5 | Semi-formally designed and tested | Structured protection |
| B3 | F-B3+E5 | EAL6 | Semi-formally verified design and tested | Security domains |
| A1 | F-B3+E6 | EAL7 | Formally verified design and tested | Verified protection |

EAL4 is commonly treated as the highest level that is practical for commercial products.

**Rainbow Series**

| Book | Topic |
|---|---|
| Orange | TCSEC |
| Red | Trusted Network Interpretation (networked systems) |
| Green | Password management |
| Tan | Audit |
| Brown | Trusted facility management |
| Aqua | Glossary |

**Certification and accreditation**

- **Certification:** Technical evaluation of whether a system meets its security requirements.
- **Accreditation:** Management's formal acceptance of the system and its residual risk, for a set period. NIST now calls this **authorization to operate (ATO)**.

**Open vs. closed systems:** Open systems use published standards and integrate easily. Closed systems are proprietary.

## Security modes

Every user needs the following for the information on the system:

| Mode | Clearance | Access approval | Need to know |
|---|---|---|---|
| **Dedicated** | All | All | All |
| **System high** | All | All | Some |
| **Compartmented** | All | Some | Some |
| **Multilevel** | Some | Some | Some |

"All" means for all information on the system. "Some" means only for the information the user will access.

## Architecture frameworks

- **Zachman:** Matrix of six questions (what, how, where, who, when, why) by six perspectives.
- **TOGAF:** Open Group framework covering business, application, data, and technology architecture. Uses an iterative development method.
- **SABSA:** Security architecture driven by business requirements, with traceability through six layers.

## Hardware and operating systems

**CPU**

- **Cycle:** Fetch, decode, execute, store.
- **Arithmetic logic unit (ALU):** Performs calculations and logic, directed by the control unit.
- **Register:** Small, very fast storage inside the CPU.
- **Supervisor (privileged) state:** Full access to CPU instructions. The kernel runs here.
- **Problem (user) state:** Limited access. Applications run here.
- **Interrupt:** Signal that an event needs the CPU's attention.
- **CISC vs. RISC:** Large set of complex instructions vs. smaller set of simple ones.
- **Pipelining:** Overlapping the steps of several instructions to increase throughput.

**Protection rings**

| Ring | Contents |
|---|---|
| 0 | Kernel |
| 1 | Other operating system components |
| 2 | Device drivers |
| 3 | User applications |

**Running multiple tasks**

| Term | Meaning |
|---|---|
| **Multitasking** | One CPU switches between tasks so they appear simultaneous |
| **Multithreading** | One process runs several threads that share memory |
| **Multiprocessing** | More than one CPU. *Symmetric* shares one OS and memory; *asymmetric* dedicates CPUs to tasks |
| **Multiprogramming** | Older, mainframe-style version of multitasking |

- **Process:** A running program and its data.
- **Thread:** A lightweight unit of execution within a process.
- **Process isolation:** Keeps each process in its own memory. **Hardware segmentation** does this physically.
- **Time-division multiplexing:** Gives each process small slots of CPU time.
- **Monolithic kernel:** All operating system code runs in kernel mode without modular separation.

**Memory**

| Type | Notes |
|---|---|
| **SRAM** | Flip-flops. Fast and expensive. Used for cache |
| **DRAM** | Capacitors that need constant refreshing. Slower and cheaper. Used for main memory |
| **ROM** | Written at the factory |
| **PROM** | Can be programmed once |
| **EPROM / UVEPROM** | Erased with ultraviolet light |
| **EEPROM** | Erased electrically |
| **Flash** | Nonvolatile, derived from EEPROM, erased in blocks |

- **Primary storage:** RAM, directly available to the CPU. Volatile.
- **Secondary storage:** Disks, SSDs, and tape. Nonvolatile.
- **Virtual memory:** Uses secondary storage to extend RAM. **Paging** moves fixed-size blocks, and **swapping** moves whole processes.
- **Virtual storage (RAM disk):** Uses RAM to imitate a disk.
- **Stack:** Memory segment that holds function calls and temporary data.
- **Random vs. sequential access:** Read any point directly (disk) vs. read from the start (tape).
- **WORM:** Write once, read many. Data cannot be changed after writing.

**Firmware** is software stored on a chip that gives low-level control of hardware. **Middleware** lets separate applications communicate.

## Computing platforms

**Cloud service models**

| Model | Customer manages |
|---|---|
| **IaaS** | Operating system and everything above it |
| **PaaS** | Applications and data |
| **SaaS** | Data, users, and settings |
| **FaaS (serverless)** | Function code and data |

The customer is always accountable for its own data.

- **Elasticity:** Resources expand and contract automatically with demand.
- **Containers:** Package an application with its dependencies and share the host's OS kernel. Lighter than virtual machines.
- **Microservices:** Small services with one function each. A modern form of **service-oriented architecture (SOA)**.
- **CASB:** Cloud access security broker. Enforces security policy between users and cloud services.
- **Grid computing:** Many distributed nodes contribute spare capacity to a large task.
- **Edge computing:** Processes data near where it is created.
- **Fog computing:** Gateway devices collect and process data between the edge and the cloud.
- **Distributed / client-server:** Processing is shared between servers and clients.
- **Mainframe / thin client:** Processing happens on one central system.
- **Peer-to-peer:** Any system can be client or server.

**Industrial control systems (ICS)**

| Type | Scope |
|---|---|
| **PLC** | Controller for a single machine or process |
| **DCS** | Coordinates PLCs and sensors within one site |
| **SCADA** | Supervises operations across large geographic areas |

**DNP3** is an open communication protocol used mainly by utilities.

## Cryptography

**Goals:** Confidentiality, integrity, authenticity, and nonrepudiation. Encryption alone does not guarantee integrity.

**Terms**

- **Cryptography:** Creating secret writing. **Cryptanalysis:** Breaking it. **Cryptology:** Both together.
- **Confusion:** Hides the relationship between the key and the ciphertext. Achieved through substitution.
- **Diffusion:** Spreads each plaintext bit across the ciphertext. Achieved through transposition.
- **Substitution:** Replaces characters. *Example: GUBBINS → JXEELQV*
- **Transposition (permutation):** Reorders characters. *Example: GUBBINS → BINBUGS*
- **Initialization vector (IV):** Random, non-secret value that prevents patterns in ciphertext.
- **Nonce:** Number used once. Helps prevent replay.
- **Work factor:** Effort needed to break a system.
- **Key clustering:** Two different keys produce the same ciphertext from the same plaintext.
- **Collision:** Two different inputs produce the same hash.
- **Encoding vs. encryption:** Encoding changes format without secrecy. Encryption requires a key.
- **Null cipher:** Hides a message inside other text. A form of steganography.
- **Code word:** Represents a word or phrase to shorten or hide it.
- **Split knowledge:** No single person holds the entire secret.
- **M of N control:** At least M of N authorized people must act together.
- **Zero-knowledge proof:** Proves you know a secret without revealing it.
- **Homomorphic encryption:** Allows computation on data while it stays encrypted.

**Classic ciphers:** Caesar is monoalphabetic. Vigenère, running key, and cipher disk are polyalphabetic.

**Boolean operations**

| A | B | AND | OR | XOR | NOR | XNOR |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 1 | 1 | 0 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 1 |

XOR combines a key with plaintext. Applying it a second time reverses it.

**Symmetric vs. asymmetric**

| | Symmetric | Asymmetric |
|---|---|---|
| **Keys** | One shared key | Public and private key pair |
| **Speed** | Fast. Used for bulk data | Slow. Used for key exchange and signatures |
| **Weakness** | Key distribution, scalability | Performance |
| **Examples** | AES, 3DES, IDEA, Skipjack, ChaCha20 | RSA, Diffie-Hellman, ElGamal, ECC |

- **Hybrid cryptography (digital envelope):** Encrypts data with a symmetric session key, then encrypts that key with the recipient's public key.
- **Stream cipher:** Encrypts one bit or byte at a time. Suits real-time traffic.
- **Block cipher:** Encrypts fixed-size blocks. Suits files and storage.
- **3DES:** 168-bit key, but about 112 bits of effective strength. NIST no longer allows it for new encryption. Use AES.
- **Skipjack:** Used in the Clipper chip with key escrow. Obsolete.

**Block cipher modes**

| Mode | How it works |
|---|---|
| **ECB** | Same plaintext block gives the same ciphertext block. Weakest. Avoid |
| **CBC** | XORs each block with the previous ciphertext block. Errors propagate |
| **CFB** | Streaming version of CBC. Errors propagate |
| **OFB** | XORs plaintext with a keystream. Errors do not propagate |
| **CTR** | Encrypts an incrementing counter. Can run in parallel. Errors do not propagate |
| **GCM** | Counter mode plus authentication. The common modern choice |

**Asymmetric algorithms**

| Algorithm | Based on |
|---|---|
| **RSA** | Factoring the product of two large primes |
| **Diffie-Hellman** | Discrete logarithms. Key exchange only |
| **ElGamal** | Discrete logarithms. Extends Diffie-Hellman |
| **ECC** | Elliptic curve discrete logarithms. Same strength with shorter keys, so it suits mobile devices |

**Which key do I use?**

| Goal | Key |
|---|---|
| Encrypt a message | Recipient's **public** key |
| Decrypt a message | Your own **private** key |
| Sign a message | Your own **private** key |
| Verify a signature | Sender's **public** key |

**Post-quantum cryptography:** Quantum computers threaten RSA, Diffie-Hellman, and ECC. In August 2024 NIST published:

- **FIPS 203 (ML-KEM):** Key encapsulation, lattice-based
- **FIPS 204 (ML-DSA):** Digital signatures, lattice-based
- **FIPS 205 (SLH-DSA):** Digital signatures, hash-based

**Integrity and signatures**

- **Hash function:** One-way function that turns any input into a fixed-length digest.
- **Checksum / CRC:** Detects accidental changes, not deliberate ones. Ethernet frames carry a 4-byte CRC as the frame check sequence.
- **Message authentication code (MAC):** Uses a shared secret key to prove integrity and origin. Does not provide nonrepudiation.
- **Digital signature:** A hash of the message signed with the sender's private key. Provides integrity, authentication, and nonrepudiation, but **not** confidentiality.

**Public key infrastructure (PKI)**

- **Digital certificate:** Binds an identity to a public key and is signed by a certificate authority. The standard is X.509.
- **Certificate authority (CA):** Issues, manages, and revokes certificates.
- **Key escrow:** A trusted third party holds a copy of a key, for example for law enforcement access.
- **Recovery agent:** Can recover data or keys if the original key is lost.

## Cryptographic attacks

| Attack | Attacker has or does |
|---|---|
| **Ciphertext only** | Only ciphertext. Hardest for the attacker. Frequency analysis is used here |
| **Known plaintext** | Matching plaintext and ciphertext |
| **Chosen plaintext** | Can encrypt text of their choice |
| **Chosen ciphertext** | Can decrypt ciphertext of their choice. RSA can be vulnerable without proper padding |
| **Linear cryptanalysis** | Known-plaintext attack using many pairs |
| **Differential cryptanalysis** | Chosen-plaintext attack comparing related inputs |
| **Meet-in-the-middle** | Known-plaintext attack on double encryption. The reason 2DES was not used |
| **On-path (man-in-the-middle)** | Sits between two parties who think they are talking directly |
| **Brute force** | Tries every key |
| **Dictionary / rainbow table** | Uses likely passwords or precomputed hashes. Salting defeats rainbow tables |
| **Birthday** | Finds hash collisions |
| **Replay** | Resends captured data. Prevented with nonces and timestamps |
| **Side-channel** | Measures power, timing, or emissions instead of attacking the algorithm |
| **Fault analysis** | Disrupts the device, for example by lowering its power, to cause useful errors |
| **Differential power analysis** | Studies power fluctuations to find the key |
| **POODLE** | Forced a downgrade to SSL 3.0, which helped end its use |

**RSA** can also be attacked through mathematics (factoring), brute force, and timing.

**P2PE vs. E2EE:** Point-to-point encryption protects card data from the moment it is read and keeps keys away from the merchant. End-to-end encryption does not make that promise about key management.

## Covert channels and emanations

- **Overt channel:** Authorized communication that follows policy.
- **Covert timing channel:** Signals information by changing the timing or use of system resources.
- **Covert storage channel:** Writes data where a process at a lower level can read it.
- **Loki:** Tool that hides data inside ICMP traffic.
- **Emanations:** Electromagnetic signals that can leak information. **TEMPEST** covers the study of and protection against them.
- **White noise:** Fake emissions that hide real ones.

**Other hardware attacks**

- **RollJam:** Blocks and captures rolling codes from car and garage remotes.
- **OpenSesame:** Brute-forces older garage doors that use fixed codes.
- **KeySweeper:** Captures and decrypts keystrokes from some wireless keyboards.

## Physical security

**Fire classes (US)**

| Class | Fuel | Suppression |
|---|---|---|
| **A** | Common combustibles such as wood and paper | Water, soda acid |
| **B** | Liquids | CO2, foam, halon substitutes |
| **C** | Electrical | CO2, halon substitutes |
| **D** | Metal | Dry powder |
| **K** | Kitchen oils and fats | Wet chemicals |

- **Halon** depletes the ozone layer, and production ended under the Montreal Protocol. Replacements include FM-200, FE-13, and Inergen.
- **Deluge system:** Releases a large volume of water from open sprinklers. Not suited to data centers.
- **Preaction system:** Needs two triggers before releasing water. The usual water-based choice for data centers.
- **Ionization detector:** Uses a small radioactive source. Reacts faster to flaming fires.
- **Photoelectric detector:** Uses light. Reacts faster to smoldering fires.

**Power problems**

| | Short | Long |
|---|---|---|
| **No power** | Fault | Blackout |
| **Low voltage** | Sag | Brownout |
| **High voltage** | Spike | Surge |

**Environment**

- **Humidity:** About 40 to 60 percent. High humidity causes corrosion, and low humidity causes static.
- **Temperature:** Roughly 64 to 80°F (18 to 27°C). Older material often says 68 to 77°F.

**Perimeter**

| Fence height | Effect |
|---|---|
| 3 to 4 ft | Deters casual trespassers |
| 6 to 7 ft | Hard to climb easily |
| 8 ft with barbed wire | Deters determined intruders |

- **Lighting:** The common exam answer is 2 foot-candles, mounted 8 feet high.
- **Capacitance motion detector:** Senses changes in an electromagnetic field around an object.
- **Lockable enclosure:** Prevents equipment theft.

---

[Previous: Asset Security](02-asset-security.md) | [Home](../README.md) | [Next: Communication and Network Security](04-communication-and-network-security.md)
