# Domain 6: Security Assessment and Testing

[Previous: Identity and Access Management](05-identity-and-access-management.md) | [Home](../README.md) | [Next: Security Operations](07-security-operations.md)

**Contents:** [Core ideas](#core-ideas) · [Audits](#audits) · [SOC reports](#soc-reports) · [Vulnerability assessment and penetration testing](#vulnerability-assessment-and-penetration-testing) · [SCAP](#scap) · [Software testing](#software-testing) · [Monitoring](#monitoring) · [Metrics](#metrics)

---

## Core ideas

- **Validation:** Are we building the *right product*? Does it meet the need?
- **Verification:** Are we building the *product right*? Does it meet the specification?
- **Security control assessment (SCA):** Checks that controls are in place, effective, and identifies strengths and weaknesses.

**Role of the security professional:** Identify risks, advise on testing, and support stakeholders.

## Audits

| Type | Performed by | Purpose |
|---|---|---|
| **Internal** | The organization's own staff | Management use |
| **External** | An outside firm | Independent assurance |
| **Third party** | An auditor working on behalf of another organization, such as a regulator or customer | Impartial results |

Some study sources use "external" for auditing your own vendors.

**Roles**

- **Senior management:** Sets the tone and supports the audit process.
- **Audit committee:** Board members who provide oversight.
- **Security officer:** Advises on security risks.
- **Compliance manager:** Ensures laws and regulations are followed.
- **Internal auditors:** Provide assurance that internal controls work.
- **External auditors:** Provide an unbiased, independent report.

**Reviews to perform regularly:** Logs (especially administrator activity), account management, and backup verification.

## SOC reports

| Report | Covers | Audience |
|---|---|---|
| **SOC 1** | Controls that affect financial reporting | Restricted |
| **SOC 2** | Security, availability, processing integrity, confidentiality, and privacy | Restricted, usually under NDA |
| **SOC 3** | Summary version of SOC 2 | Public. Often used for marketing |

| Type | Covers |
|---|---|
| **Type 1** | Design of controls at a *point in time* |
| **Type 2** | Design and *operating effectiveness* over a period, often 6 to 12 months |

**SSAE 18** is the US standard for these reports. **ISAE 3402** is its international counterpart for controls relevant to financial reporting.

## Vulnerability assessment and penetration testing

A **vulnerability assessment** finds weaknesses. A **penetration test** also exploits them. The difference between penetration testing and hacking is **permission**, which must be in writing.

**Penetration testing steps**

1. **Planning:** Scope, rules of engagement, and written authorization.
2. **Reconnaissance (footprinting):** Gather public information, such as WHOIS records.
3. **Scanning and enumeration:** Find live hosts, open ports, and services.
4. **Vulnerability analysis:** Identify weaknesses.
5. **Exploitation:** Attempt to use them.
6. **Reporting:** Document findings, severity, and recommendations.

**Tester's knowledge**

- **Black box:** None. **Gray box:** Partial. **White box:** Full.
- **Blind test:** The tester has little information. **Double-blind:** The security team is not told either. **Targeted test:** Both sides know.
- **Overt vs. covert testing:** IT staff are aware vs. unaware.

**Scanning**

- **IP probe (ping sweep):** Finds which addresses respond.
- **Port scan:** Finds listening services.
- **Banner grabbing:** Reads service responses to identify software and version.
- **Fingerprinting:** Identifies a system from how it forms packets.

| Nmap result | Meaning |
|---|---|
| **Open** | An application is accepting connections |
| **Closed** | Reachable, but nothing is listening |
| **Filtered** | A firewall prevents Nmap from telling |

**Breach and attack simulation (BAS):** Automates simulated attacks to test controls continuously.

**Responsible disclosure:** Privately reporting a vulnerability to the vendor and allowing time for a fix.

## SCAP

The Security Content Automation Protocol is a set of standards for sharing vulnerability information.

| Component | Purpose |
|---|---|
| **CVE** | Names vulnerabilities |
| **CVSS** | Scores severity from 0 to 10 |
| **CCE** | Names configuration issues |
| **CPE** | Names operating systems, applications, and devices |
| **XCCDF** | Language for security checklists |
| **OVAL** | Language for testing procedures |

**CVSS metric groups**

| Group | Covers |
|---|---|
| **Base** | Severity that does not change over time |
| **Temporal (v3.1) / Threat (v4.0)** | Factors that change, such as whether an exploit exists |
| **Environmental** | Impact in your specific environment |
| **Supplemental (v4.0)** | Extra context that does not affect the score |

## Software testing

**By scope**

| Test | Focus |
|---|---|
| **Unit** | Individual components |
| **Interface** | How components and users connect |
| **Integration** | Components working together |
| **System** | The whole system |
| **Acceptance** | Whether it meets the customer's requirements |
| **Installation** | Installation and first use |
| **Regression** | Whether a change broke something that worked |

**By method**

- **SAST (static):** Examines source code without running it. White box.
- **DAST (dynamic):** Tests a running application. Usually black box.
- **RASP:** Runs with the application and blocks malicious behavior in real time.
- **Fuzzing:** Sends random or malformed input.
  - **Mutation (dumb):** Changes existing input.
  - **Generational (smart):** Builds new input from knowledge of the format.
- **Fagan inspection:** The most formal code review. Planning, overview, preparation, inspection, rework, follow-up.
- **Stress / load testing:** Checks behavior under heavy use. Realistic workloads give the most accurate results.
- **Smoke test:** Quick check of the most important functions after a change.
- **Canary release:** Sends a change to a small group of users first.
- **Reasonableness check:** Confirms that output falls within expected limits.

**By expectation**

| Test | Question | Example |
|---|---|---|
| **Positive** | Does it work with normal input? | Correct password |
| **Negative** | Does it handle bad input properly? | Wrong password |
| **Misuse / abuse case** | Can someone break or abuse it? | Attempted SQL injection |

**Choosing test inputs**

- **Equivalence partitioning:** Divides inputs into groups that behave the same way, and tests one from each.
- **Boundary value analysis:** Tests values at the edges of each group.
- **Decision table analysis:** Lists input combinations and expected results in a table.
- **State-based analysis:** Compares actual and expected states. Useful for GUIs and protocols.
- **Combinatorial testing:** Tests combinations of inputs. **Pairwise** testing covers every pair of values.

**Coverage**

- **Condition coverage:** Every condition is tested as both true and false.
- **Loop coverage:** Loops run zero, one, two, and many times.
- **Traceability matrix:** Maps requirements to tests to show that each one is covered.

## Monitoring

- **Real user monitoring (RUM):** Passively watches real users.
- **Synthetic monitoring (transactions):** Runs scripted actions to test functions and performance.

## Metrics

| Metric | Looks | Tells you | Example |
|---|---|---|---|
| **KPI** | Backward | How well you met your goals | Percent uptime |
| **KRI** | Forward | How your risk exposure is changing | Rising number of unpatched systems |

**SMART metrics:** Specific, Measurable, Achievable, Relevant, Timely.

---

[Previous: Identity and Access Management](05-identity-and-access-management.md) | [Home](../README.md) | [Next: Security Operations](07-security-operations.md)
