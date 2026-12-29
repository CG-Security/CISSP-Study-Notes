# Domain 7: Security Operations

[Previous: Security Assessment and Testing](06-security-assessment-and-testing.md) | [Home](../README.md) | [Next: Software Development Security](08-software-development-security.md)

**Contents:** [Operations principles](#operations-principles) · [Logging and monitoring](#logging-and-monitoring) · [Incident response](#incident-response) · [Investigations and evidence](#investigations-and-evidence) · [Change and patch management](#change-and-patch-management) · [Fault tolerance and RAID](#fault-tolerance-and-raid) · [Backups](#backups) · [Business continuity and disaster recovery](#business-continuity-and-disaster-recovery) · [Types of attacks and attackers](#types-of-attacks-and-attackers)

---

## Operations principles

- **Separation of duties, least privilege, and need to know:** See [Domain 5](05-identity-and-access-management.md#access-control-principles).
- **Job rotation:** Moves people between roles. Reduces single points of failure and helps reveal fraud.
- **Mandatory vacation:** Someone else covers the job, which can expose fraud.
- **Secure provisioning:** Deploys and maintains resources securely, for example with hardened images.

**Administrative roles**

| Role | Responsibility |
|---|---|
| **Security administrator** | User accounts, security oversight, reviewing audit data |
| **System administrator** | Monitors and maintains systems |
| **System operator** | Runs daily operations, often on mainframes |
| **Power user** | Has more privileges than an ordinary user |

**Mobile features:** **Geofencing** restricts access by location. **Geotagging** adds location data to files. **Rooting** or jailbreaking bypasses built-in security restrictions.

**Device ownership**

| Model | Who buys it | Personal use |
|---|---|---|
| **BYOD** | Employee | Yes |
| **CYOD** | Company, or employee from an approved list | Usually |
| **COPE** | Company | Yes |

## Logging and monitoring

**Common logs:** Security, system, application, firewall, and proxy.

**SIEM capabilities**

1. **Aggregation:** Collects logs in one place.
2. **Normalization:** Converts them to a common format.
3. **Correlation:** Links related events.
4. **Secure storage:** Protects logs from tampering.
5. **Analysis and reporting:** Applies rules to find what matters.

- **UEBA:** Learns normal user and device behavior, then flags anomalies.
- **Security Onion:** Open-source platform for network monitoring and log analysis.
- **Audit trail:** Records used to reconstruct events and support accountability.
- **Sampling:** Reviews a representative part of the data. **Statistical sampling** uses mathematics to choose it.
- **Clipping level:** Nonstatistical sampling that records only events above a threshold.
- **Circular overwrite:** Replaces the oldest entries when a log is full.

**Syslog severity levels**

*Mnemonic: Everyone Always Carries Ecstatic, Worrisome, Noisy, Indecisive Devils*

| Level | Name |
|---|---|
| 0 | Emergency |
| 1 | Alert |
| 2 | Critical |
| 3 | Error |
| 4 | Warning |
| 5 | Notice |
| 6 | Informational |
| 7 | Debug |

## Incident response

*Mnemonic: DRMRRRL. Preparation comes before all of it.*

| Phase | What happens |
|---|---|
| **Preparation** | Training, policies, procedures, and tools |
| **Detection** | Find a possible incident through logs, alerts, or users |
| **Response** | Triage, decide whether it is an incident, activate the team |
| **Mitigation** | Contain the incident and limit damage |
| **Reporting** | Inform management, legal, customers, and law enforcement as required. Continues throughout |
| **Recovery** | Restore systems to normal and monitor them closely |
| **Remediation** | Find and fix the root cause |
| **Lessons learned** | Review and improve |

**Root cause analysis:** Finds the underlying weakness that allowed the incident.

NIST SP 800-61 Revision 3 (April 2025) maps incident response to the six CSF 2.0 functions. The phases above are still the ones to know for the exam.

## Investigations and evidence

**Investigation types:** Administrative (internal policy), criminal, civil, and regulatory.

**Evidence must be:** Authentic, accurate, complete, convincing, and admissible.

| Evidence | Meaning |
|---|---|
| **Real** | Physical objects, such as a hard drive |
| **Documentary** | Written items, such as logs and contracts |
| **Testimonial** | Statements by witnesses |
| **Direct** | Proves a fact without inference, such as eyewitness testimony |
| **Circumstantial** | Suggests a fact through inference |
| **Corroborative** | Supports other evidence. Cannot stand alone |
| **Conclusive** | Cannot be contradicted |
| **Secondary** | A copy |
| **Hearsay** | Secondhand. Usually not admissible, though business records are a common exception |
| **Opinion** | From experts or non-experts |

- **Best evidence rule:** Courts prefer the original.
- **Chain of custody:** Documents who handled evidence, when, and why.
- **Motive, opportunity, means (MOM):** Guides who is investigated.
- **Locard's exchange principle:** Every crime takes something from the scene and leaves something behind.
- **Artifacts:** Traces left by activity on a system.
- **eDiscovery:** Identifying, preserving, and producing electronic information for legal proceedings.

**Forensics**

- Make a forensic copy, work from the copy, and use **hashes** to prove that nothing changed.
- **Media analysis:** Storage devices and deleted files.
- **Network analysis:** Traffic and logs.
- **Software analysis:** Decompiling and reverse engineering.
- **Hardware / embedded device analysis:** Specialized devices.
- **NIST CFTT:** Tests computer forensics tools.
- **IACIS certifications:** CFCE, CAWFE, and ICMDE.

## Change and patch management

**Change management**

*Mnemonic: Radical Reasons Always Turn Serious Damage*

1. **R**equest the change
2. **R**eview its impact and risk
3. **A**pprove or reject it
4. **T**est it
5. **S**chedule, notify those affected, and implement it
6. **D**ocument it and report the results

**Configuration management:** Establishes a baseline and tracks changes to it.

**Patch management:** Evaluate, test, approve, deploy, verify.

**Vulnerability management:** Regular scans plus periodic assessments. Scanners detect *known* weaknesses, missing patches, and weak settings.

**System failure recovery**

| Type | What happens |
|---|---|
| **System reboot** | Controlled shutdown after detecting a problem |
| **Emergency restart** | Restart after an uncontrolled failure |
| **System cold start** | Normal recovery fails, and someone must step in |

## Fault tolerance and RAID

| Level | Method | Minimum drives | Survives |
|---|---|---|---|
| **0** | Striping | 2 | No failures. Best performance only |
| **1** | Mirroring | 2 | One drive |
| **5** | Striping with distributed parity | 3 | One drive |
| **6** | Striping with double parity | 4 | Two drives |
| **10 (1+0)** | Striping across mirrors | 4 | One drive per mirror |

- **RAID 2** stripes bits, and **RAID 4** stripes blocks with a dedicated parity disk. Both are rare.
- **Parity:** An XOR calculation that lets a failed drive be rebuilt.
- RAID improves availability. It is **not** a backup.
- **Failover:** Standby equipment takes over automatically. A **heartbeat** signal detects failure.
- **Active-active cluster:** All systems share the load.
- **Active-passive cluster:** The standby system takes over when the primary fails.

**Reliability**

- **MTBF:** Mean time between failures, for repairable items.
- **MTTF:** Mean time to failure, for items that are replaced instead of repaired.
- **MTTR:** Mean time to repair.

## Backups

| Type | Copies | Archive bit | Backup speed | Restore speed | Needed to restore |
|---|---|---|---|---|---|
| **Full** | Everything | Cleared | Slowest | Fastest | Last full |
| **Differential** | Changes since the last **full** | Not cleared | Medium | Medium | Last full + last differential |
| **Incremental** | Changes since the last **full or incremental** | Cleared | Fastest | Slowest | Last full + every incremental since |

**Example:** Full backup on Saturday, failure after Friday's backup. Daily full needs 1 backup, differential needs 2, and incremental needs 6 (the full plus Monday to Friday).

- **Archive bit:** 1 means a backup is needed, and 0 means it is not.
- **Mirror:** Exact, uncompressed copy.
- **FIFO rotation:** Reuses the oldest tape first.
- **Grandfather-father-son:** Keeps daily, weekly, and monthly backups.
- **Tape library (jukebox):** Loads tapes automatically.
- **Hierarchical storage management:** Moves data between fast and cheap storage automatically.

**Database recovery**

| Method | What is sent |
|---|---|
| **Electronic vaulting** | Bulk database backups, on a schedule |
| **Remote journaling** | Transaction logs, close to real time |
| **Remote mirroring** | A live copy. Fastest recovery and most expensive |

**Database shadowing** keeps a second copy that clients do not use. **Replication** keeps copies that clients can use.

## Business continuity and disaster recovery

BCP goals, the BIA, and planning steps are in [Domain 1](01-security-and-risk-management.md#business-continuity-planning).

**Plans**

| Plan | Purpose |
|---|---|
| **BCP** | Keeps the business running during a disruption |
| **DRP** | Restores IT systems after a disaster |
| **COOP** | Sustains essential functions at an alternate site for up to 30 days |
| **BRP** | Returns the business to normal operations |
| **OEP** | Protects people in a facility during an emergency |

**Recovery times**

| Term | Meaning |
|---|---|
| **RPO** | How much data you can afford to lose, measured in time |
| **RTO** | Target time to restore a system |
| **WRT** | Time to verify and configure systems after they are restored |
| **MTD / MAD** | Longest outage the business can survive |

**RTO + WRT must not exceed MTD.** RPO looks backward from the disaster. The others look forward.

**Recovery sites**

| Site | What it has | Recovery time | Cost |
|---|---|---|---|
| **Hot** | Equipment and near-real-time data | Hours or less | High |
| **Warm** | Equipment and connectivity, but data must be restored | Hours to days | Medium |
| **Cold** | Space, power, and cooling | Weeks | Low |

- **Mobile site:** Trailers or other movable units.
- **Service bureau:** Leases computing capacity.
- **Subscription service:** Contracted recovery site. Transfers some of the risk to the provider.
- **Reciprocal (mutual assistance) agreement:** Two organizations agree to help each other. Cheap, but hard to enforce.

**Recovery team:** Restores critical functions at the alternate site. **Salvage team:** Restores the primary site.

**Testing the plan (least to most disruptive)**

| Test | What happens |
|---|---|
| **Read-through (checklist)** | Copies are distributed and reviewed |
| **Structured walk-through (tabletop)** | The team talks through a scenario together |
| **Simulation** | The team practices its response to a scenario. Some noncritical measures may be tested |
| **Parallel** | The recovery site is activated while the primary site keeps running |
| **Full interruption** | The primary site is shut down and operations move to the recovery site |

## Types of attacks and attackers

| Motive | Goal |
|---|---|
| **Military and intelligence** | Classified information |
| **Business** | Competitive information or disruption |
| **Financial** | Money or services |
| **Terrorist** | Fear and disruption |
| **Grudge** | Revenge |
| **Thrill** | Fun or status |

- **Espionage:** Stealing secrets, often for a competitor or a government.
- **Sabotage:** Deliberate damage, often by a disgruntled insider.

Denial-of-service attacks are listed in [Domain 4](04-communication-and-network-security.md#network-attacks).

---

[Previous: Security Assessment and Testing](06-security-assessment-and-testing.md) | [Home](../README.md) | [Next: Software Development Security](08-software-development-security.md)
