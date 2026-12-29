# Domain 8: Software Development Security

[Previous: Security Operations](07-security-operations.md) | [Home](../README.md)

**Contents:** [Software development life cycle](#software-development-life-cycle) · [Development methods](#development-methods) · [Maturity models](#maturity-models) · [Programming concepts](#programming-concepts) · [Databases](#databases) · [Application attacks and defenses](#application-attacks-and-defenses) · [Malicious code](#malicious-code) · [APIs and mobile code](#apis-and-mobile-code) · [Artificial intelligence](#artificial-intelligence) · [Acquired software](#acquired-software)

---

## Software development life cycle

Security should be built in from the start, not added at the end.

**General phases**

1. Initiation and planning
2. Functional requirements
3. System design
4. Development
5. Testing, including acceptance testing
6. Certification and accreditation
7. Implementation (release)
8. Operations, maintenance, and disposal

*Short mnemonic: Real Developers Ideas Take Effort. Requirements, Design, Implementation, Testing, Evolution.*

**Security at each stage**

| Stage | Security activity |
|---|---|
| **Plan** | Gather security requirements |
| **Design** | Choose controls and perform threat modeling |
| **Develop** | Secure coding and code review |
| **Deploy** | Final testing and secure configuration |
| **Operate** | Monitoring, patching, and configuration reviews |
| **Retire** | Safe disposal or migration of data |

**Microsoft Security Development Lifecycle**

| Phase | Activities |
|---|---|
| **Training** | Core security training |
| **Requirements** | Security requirements, quality gates, risk assessment |
| **Design** | Attack surface analysis, threat modeling |
| **Implementation** | Approved tools, no unsafe functions, static analysis |
| **Verification** | Dynamic analysis, fuzzing, attack surface review |
| **Release** | Incident response plan, final security review |
| **Response** | Carry out the response plan |

These are the classic phases. Microsoft now presents the SDL as a set of continuous practices.

**NIST Secure Software Development Framework (SSDF, SP 800-218):** Four groups of practices: prepare the organization, protect the software, produce well-secured software, and respond to vulnerabilities.

## Development methods

| Method | Key idea |
|---|---|
| **Waterfall** | Sequential phases |
| **Sashimi** | Waterfall with overlapping phases |
| **Spiral** | Repeated cycles, each with a risk analysis |
| **Agile** | Short iterations with frequent feedback |
| **DevOps / DevSecOps** | Development and operations work together, with security built in |

**Agile values**

- People and communication matter more than process and tooling.
- A working product matters more than exhaustive paperwork.
- Partnering with the customer matters more than haggling over contract terms.
- Adapting matters more than sticking to the original plan.

**CI/CD**

- **Continuous integration:** Merge and test small changes often.
- **Continuous delivery:** Changes are always ready to release.
- **Continuous deployment:** Changes that pass testing are released automatically.

**Pipeline security:** Control access, keep secrets out of code, scan automatically, and version every release.

**Planning tools:** A **Gantt chart** shows tasks over time. **PERT** estimates schedules using dependencies and uncertainty.

**Release control:** Confirms that changes pass acceptance testing before release.

**Tools**

- **Integrated development environment (IDE):** Combines an editor, debugger, and build tools.
- **Code repository:** Stores and versions source code. Protect access to it.
- **Runtime environment:** What a program needs in order to run.
- **Library:** Reusable code. A **DLL** is a Windows shared library.

## Maturity models

**Capability Maturity Model (SW-CMM)**

| Level | Name | Meaning |
|---|---|---|
| 1 | **Initial** | Ad hoc and reactive |
| 2 | **Repeatable** | Basic project management |
| 3 | **Defined** | Documented, standardized processes |
| 4 | **Managed** | Measured with metrics |
| 5 | **Optimizing** | Continuous improvement |

**IDEAL model:** Initiating, Diagnosing, Establishing, Acting, Learning. A cycle for improving software processes.

**OWASP SAMM:** Measures software security across governance, design, implementation, verification, and operations.

## Programming concepts

**Language generations**

| Generation | Type |
|---|---|
| 1GL | Machine language |
| 2GL | Assembly language |
| 3GL | High-level languages, such as C, Java, and Python |
| 4GL | Closer to natural language, such as SQL |
| 5GL | Visual or constraint-based |

**Translators**

- **Assembler:** Assembly to machine code.
- **Compiler:** Whole program to machine code before it runs.
- **Interpreter:** Translates line by line while running.

**Object-oriented programming**

- **Object:** Combines data and the methods that use it.
- **Encapsulation:** Hides internal data and exposes only what is needed.
- **Abstraction:** Users do not need to know how an object works inside.
- **Inheritance:** A class receives features from a parent class.
- **Polymorphism:** The same call behaves differently depending on context. *Example: "+" adds numbers or joins text.*
- **Polyinstantiation:** Several instances with the same name hold different data.
- **Delegation:** Passes a request to another object.

| Term | Meaning | Best |
|---|---|---|
| **Coupling** | How much modules depend on each other | Low |
| **Cohesion** | How focused a module is on one purpose | High |

**Distributed objects:** **CORBA** connects programs across languages and platforms, and **DCOM** is Microsoft's version. Both are legacy.

**Software size and quality**

- **Lines of code (LoC):** Size by number of lines.
- **Function points:** Size by functionality delivered to the user.
- **Defect density:** Defects per amount of code.
- **Risk density:** Security issues ranked by risk per amount of code.

**Type-safe language:** Prevents a variable from holding the wrong kind of data.

**Obfuscation**

- **Lexical:** Renames items and removes comments.
- **Data:** Changes data structures.
- **Control flow:** Rearranges logic.
- **Prevention:** Defeats decompilers and automated tools.

## Databases

**Relational terms**

| Term | Also called |
|---|---|
| **Table** | Relation |
| **Row** | Record, tuple |
| **Column** | Field, attribute |
| **Schema** | The structure that defines the database |

**Keys**

- **Candidate key:** Any column or set of columns that could uniquely identify a row.
- **Primary key:** The candidate key chosen for the table.
- **Foreign key:** Refers to a primary key in another table.

**Integrity**

- **Entity:** Every row has a unique primary key that is not null.
- **Referential:** Every foreign key matches an existing primary key.
- **Semantic:** Every value fits its data type and rules.

**ACID transactions**

- **Atomicity:** All or nothing.
- **Consistency:** Follows all database rules.
- **Isolation:** Transactions do not affect each other.
- **Durability:** Committed changes are kept.

**Normalization** reduces redundancy:

- **1NF:** No repeating groups. Each field holds one value.
- **2NF:** 1NF, and every non-key field depends on the *whole* primary key.
- **3NF:** 2NF, and non-key fields depend *only* on the primary key.

**Languages**

| Type | Purpose | Examples |
|---|---|---|
| **DDL** | Defines structure | CREATE, ALTER, DROP |
| **DML** | Works with data | SELECT, INSERT, UPDATE, DELETE |
| **DCL** | Controls access | GRANT, REVOKE |

**Concurrency control:** **Locks** stop two users from changing the same data at the same time.

**Database models:** A **hierarchical** model is a tree (one-to-many). A **relational** model uses linked tables and supports one-to-one, one-to-many, and many-to-many relationships.

**Relational model parts:** Structure, manipulation, and constraints.

**Other terms**

- **DBMS:** Software that manages databases.
- **OLTP:** Processes transactions as they happen.
- **ADO:** Microsoft interface for accessing data.
- **DDE:** Older Windows method for sharing data between programs.

**Database security threats**

| Threat | Meaning | Defense |
|---|---|---|
| **Aggregation** | Combining less sensitive data to create sensitive data | Need to know, least privilege |
| **Inference** | Deducing sensitive data | Polyinstantiation, partitioning, blurring data |

**Database polyinstantiation:** Rows that appear to share a primary key but hold different data for each classification level.

## Application attacks and defenses

| Attack | What happens | Defense |
|---|---|---|
| **Buffer overflow** | Input exceeds the buffer and overwrites memory | Bounds checking, ASLR, type-safe languages |
| **SQL injection** | Input is treated as SQL commands | Parameterized queries (bind variables), input validation |
| **Stored XSS** | Malicious script is saved on a site and runs in visitors' browsers | Output encoding, input validation, content security policy |
| **Reflected XSS** | Script in a link is sent back by the site and runs in the victim's browser | Same as above |
| **CSRF (XSRF)** | A logged-in user's browser sends a request the user did not intend | Anti-CSRF tokens, SameSite cookies, reauthentication |
| **Directory traversal** | `../` reaches files outside the web folder. **Double encoding** can hide it (`%252F`) | Validate after decoding, limit file permissions |
| **Forced browsing** | Guessing URLs to reach unlinked pages | Check authorization on every page |
| **Race condition (TOCTOU)** | State changes between the check and the use | Locking, atomic operations |
| **Session hijacking** | Taking over a valid session | Secure cookies, TLS, timeouts |

**XSS vs. CSRF:** XSS abuses the *user's trust in a site* and runs in the browser. CSRF abuses the *site's trust in the user's browser* and acts on the server.

**Input validation** checks data before it is processed. **Output encoding** makes sure data is displayed as text and not run as code. Validate on the server, because client-side checks can be bypassed.

**Memory protection**

- **ASLR:** Loads code at random memory addresses.
- **Heap metadata protection:** Stops the program if heap data is corrupted.
- **Pointer encoding:** XORs pointers with a random value.
- **Garbage collection:** Automatically frees unused memory.
- **Memory leak:** Memory that a program never releases.
- **Object reuse:** Leftover data in memory or storage becomes available to another process. Clear it before reuse.

**Error handling:** Use structures such as `try...catch`, fail securely, and do not reveal details to users.

**Other weaknesses:** Unpatched software, default settings and credentials, and sample code left in place.

**OWASP Top 10** is the best-known list of web application risks.

## Malicious code

- **Multipartite virus:** Spreads in more than one way, such as through the boot sector and files.
- **Polymorphic virus:** Changes its code to avoid signature detection.
- **Packer:** Compresses an executable. Often used to hide malware.
- **Sandbox:** Isolated environment that limits what code can do.

## APIs and mobile code

| | REST | SOAP |
|---|---|---|
| **Style** | Flexible and lightweight | Strict standard |
| **Format** | JSON, XML, and others | XML only |
| **Strength** | Simple and fast | Built-in error handling and security extensions |

**Mobile code** runs on a client after being downloaded. **Java applets** used a sandbox, and **ActiveX** relied on digital signatures. Both are obsolete. JavaScript is the main example today.

**XML** is a standard, extensible format for structured data.

## Artificial intelligence

- **Expert system:** A **knowledge base** of if/then rules plus an **inference engine** that draws conclusions.
- **Machine learning:** Finds patterns in data.
- **Neural network:** Layers of calculations, loosely modeled on the brain, that need extensive training.

## Acquired software

- **Software escrow:** A third party holds the source code in case the vendor goes out of business.
- **Certification:** Technical evaluation against security requirements.
- **Accreditation:** Management accepts the software and its residual risk.
- **Software bill of materials (SBOM):** Lists the components in a product, which helps track vulnerable dependencies.

---

[Previous: Security Operations](07-security-operations.md) | [Home](../README.md)
