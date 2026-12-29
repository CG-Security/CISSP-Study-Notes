# Domain 1: Security and Risk Management

[Home](../README.md) | [Next: Asset Security](02-asset-security.md)

**Contents:** [Ethics](#ethics) · [Governance documents](#governance-documents) · [Due care and due diligence](#due-care-and-due-diligence) · [Planning horizons](#planning-horizons) · [Risk management](#risk-management) · [Quantitative risk analysis](#quantitative-risk-analysis) · [Security controls](#security-controls) · [Threat modeling](#threat-modeling) · [Frameworks and standards](#frameworks-and-standards) · [Laws and privacy](#laws-and-privacy) · [Intellectual property and licensing](#intellectual-property-and-licensing) · [Business continuity planning](#business-continuity-planning) · [Personnel and third parties](#personnel-and-third-parties)

---

## Ethics

**ISC2 Code of Ethics canons, summarized in priority order:**

1. Put society, public trust, and the infrastructure first.
2. Be honest, fair, responsible, and lawful.
3. Serve the people you work for carefully and competently.
4. Support and defend the profession.

**RFC 1087** is an Internet Architecture Board policy statement that promotes responsible use of the internet and lists five categories of unethical activity.

## Governance documents

| Document | Purpose | Mandatory? |
|---|---|---|
| **Policy** | High-level statement of management's goals and objectives. Provides authority | Yes |
| **Standard** | Specific hardware, software, mechanisms, or products that must be used | Yes |
| **Baseline** | Minimum level of security that systems must meet | Yes |
| **Procedure** | Detailed, step-by-step instructions | Yes |
| **Guideline** | Recommended actions, used when no specific standard applies | No |

**Which one do I look at?**

- *Why* must I do this? Policy.
- *What* configuration is required? Standard or baseline.
- *How* do I do it? Procedure.
- *What is best practice?* Guideline.

**Policy types:** Regulatory (required by law or industry), advisory (strongly suggested behavior and consequences), and informative (background only).

**Topic-specific policies**

- **Information policy:** Classifications, access levels, and how information is stored and transmitted.
- **Security policy:** Technology used to control access to and distribution of information.
- **System security policy:** Approved hardware and software, and the steps that protect the infrastructure.

**Acceptable use policy (AUP):** Defines acceptable behavior, along with roles and responsibilities.

**Accountability vs. responsibility**

- **Accountability:** Where the buck stops. Ultimate ownership, answerability, and liability. It cannot be delegated.
- **Responsibility:** The doer, in charge of a task or event. Several people can share it, and it can be delegated.

## Due care and due diligence

| | Due diligence | Due care |
|---|---|---|
| **Idea** | Investigate and plan | Act reasonably |
| **When** | Before the decision | After the decision, and in the moment |
| **Think** | "Do detect" | "Do correct" |
| **Examples** | Researching laws, standards, and best practices; assessing vendors; background checks | Reporting incidents, delivering awareness training, disabling access promptly, patching |

**Prudent person rule:** Doing what a reasonable, competent person would do in the same situation. Due care is measured against it.

Together, due care and due diligence reduce senior management's culpability and liability when a loss occurs.

## Planning horizons

| Plan | Horizon | Example |
|---|---|---|
| **Strategic** | Long term, about 5 years. Includes a risk assessment | Build a disaster recovery site within five years |
| **Tactical** | Midterm, about 1 year | Install servers in Q3 and set up backups in Q4 |
| **Operational** | Short term, monthly or quarterly. Highly detailed | Attach storage to the servers next week |

## Risk management

**Core terms**

- **Asset:** Anything of value to the organization.
- **Threat:** Anything that could exploit a vulnerability, such as a thief.
- **Vulnerability:** A weakness that a threat can exploit.
- **Risk:** The possibility and likelihood of harm. Risk = Threat × Vulnerability.
- **Impact:** The resulting harm, in money or in human health and safety.
- **Risk assessment:** Identifying and evaluating risks.
- **Risk management:** Deciding cost-effectively what to do about them.

**Types of risk**

- **Inherent risk:** Risk that exists before any controls are applied.
- **Total risk:** Risk faced if no safeguards were implemented. Threats × Vulnerabilities × Asset value.
- **Controls gap:** The amount of risk removed by safeguards.
- **Residual risk:** What remains after controls, which management accepts. Total risk − Controls gap.

**Risk responses**

| Response | Meaning |
|---|---|
| **Accept** | Live with the risk because protection costs more than the likely loss. Must be a documented management decision |
| **Avoid** | Stop the activity or remove the technology |
| **Mitigate** | Apply controls to reduce likelihood or impact |
| **Transfer** | Shift the financial impact to a third party, such as an insurer |

**NIST Risk Management Framework (SP 800-37)**

*Mnemonic: People Can See I Am Always Monitoring*

1. **P**repare to execute the RMF
2. **C**ategorize information systems
3. **S**elect security controls
4. **I**mplement security controls
5. **A**ssess security controls
6. **A**uthorize the system
7. **M**onitor security controls

**Other risk methods**

- **CRAMM:** Three-stage approach covering technical and nontechnical security.
- **FRAP:** Low-cost method that evaluates one system or process at a time.
- **SOMAP:** Open-source method for evaluating and managing risk.
- **Spanning tree analysis:** Builds a tree of all possible threats, then prunes those that do not apply.
- **Value at risk (VaR):** Profiles acceptable risk to find the most cost-effective mitigation.

**Supply chain risk management (SCRM):** A structured approach to managing risk in sourced components, software, and services.

## Quantitative risk analysis

| Term | Meaning | Formula |
|---|---|---|
| **AV** | Asset value | |
| **EF** | Exposure factor: percentage of the asset lost in one event | |
| **SLE** | Single loss expectancy | AV × EF |
| **ARO** | Annualized rate of occurrence | |
| **ALE** | Annualized loss expectancy | SLE × ARO |
| **Safeguard value** | Whether a control is worth its cost | ALE before − ALE after − Annual cost of safeguard |

**Example:** A $100,000 asset with an EF of 30% has an SLE of $30,000. If the event is expected once every two years (ARO 0.5), the ALE is $15,000.

**Steps**

1. Inventory assets and assign values (AV).
2. Identify threats and calculate EF and SLE.
3. Estimate the likelihood of each threat (ARO).
4. Calculate the potential annual loss (ALE).
5. Research countermeasures and recalculate ARO and ALE.
6. Perform a cost/benefit analysis of each countermeasure.

**Qualitative analysis** uses judgment, scenarios, and ratings instead of numbers. The **Delphi technique** collects anonymous feedback in rounds until the group reaches consensus.

## Security controls

**Safeguards** are proactive. **Countermeasures** are reactive. Good controls mitigate risk, are transparent to users, are hard to bypass, and are cost-effective.

**Control categories:** Administrative (management), technical (logical), and physical. Some sources use management, operational, and technical instead, where operational controls are carried out by people.

| Type | Purpose | Physical | Technical | Administrative |
|---|---|---|---|---|
| **Preventive** | Stop unwanted activity | Locks, mantraps, badges | Firewalls, IPS, antivirus | Training, hiring practices |
| **Detective** | Discover unwanted activity | Motion detectors, cameras | IDS, log alerts | Audit trails, reviews, mandatory vacation |
| **Corrective** | Return systems to normal | Backup generator | Patching, malware removal | Incident response team |
| **Deterrent** | Discourage violations | Warning signs, fences | Warning banners | Published consequences |
| **Compensating** | Alternative when the main control is missing, too costly, or too restrictive | Guard when a card reader fails | Extra monitoring where MFA is not possible | Manual checks |
| **Recovery** | Restore capability after an incident. More advanced than corrective | Alternate site | Backups, system images, clustering | DRP |
| **Directive** | Direct or confine behavior | Exit signs, checkpoints | Login notices | Policies, reporting instructions |

One control can fit several types. A security guard can deter, detect, and prevent.

**Functional order of controls:** Deter, deny, detect, delay, determine, decide.

**Defense in depth** (concentric circle security): Several independent layers working toward one goal.

## Threat modeling

The goal is to identify and reduce threats, either proactively during design or reactively after deployment. Models can focus on assets, attackers, or software.

| Model | Focus |
|---|---|
| **STRIDE** | Microsoft. Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege |
| **PASTA** | Process for Attack Simulation and Threat Analysis. Seven stages, risk-centric, based on asset value |
| **VAST** | Visual, Agile, and Simple Threat. Built for Agile teams |
| **Trike** | Open source. Focused on acceptable risk and a requirements model |
| **DREAD** | Rates threats: Damage, Reproducibility, Exploitability, Affected users, Discoverability |

**Reduction analysis** breaks a system down to find:

- **Trust boundaries:** Where the level of trust changes.
- **Data flow paths:** How data moves between locations.
- **Input points:** Where external input is received.
- **Privileged operations:** Activity that needs more than standard rights.
- **Security stance and approach:** Declared policies, foundations, and assumptions.

**MITRE ATT&CK** is a knowledge base of adversary tactics and techniques seen in real attacks, used to map detection and defenses.

## Frameworks and standards

**ISO**

| Standard | Covers |
|---|---|
| **27001** | Requirements for an information security management system (ISMS) |
| **27002** | Guidance on security controls. Replaced ISO 17799 |
| **27017** | Cloud security controls |
| **27037** | Identifying, collecting, and preserving digital evidence |
| **27050** | eDiscovery |
| **27701** | Privacy information management |
| **31000** | Risk management |
| **15408** | Common Criteria |
| **15288** | Systems engineering life cycle processes |

**NIST and FIPS**

| Publication | Covers |
|---|---|
| **CSF 2.0** | Govern, Identify, Protect, Detect, Respond, Recover |
| **SP 800-18** | Developing system security plans |
| **SP 800-30** | Conducting risk assessments |
| **SP 800-34** | Contingency planning |
| **SP 800-37** | Risk Management Framework |
| **SP 800-53** | Security and privacy controls |
| **SP 800-57** | Cryptographic key management |
| **SP 800-61** | Incident response |
| **SP 800-66** | Implementing the HIPAA Security Rule |
| **SP 800-88** | Media sanitization |
| **SP 800-122** | Protecting PII |
| **SP 800-137** | Continuous monitoring |
| **SP 800-145** | Definition of cloud computing |
| **FIPS 199** | Categorizing federal information and systems |
| **FIPS 200** | Minimum security requirements for federal systems |

SP 800-14 and SP 800-27 have been withdrawn but still appear in older study material.

**Other frameworks**

- **COBIT:** ISACA framework for governance and management of enterprise IT. The five COBIT 5 principles are: meet stakeholder needs, cover the enterprise end to end, apply a single integrated framework, enable a holistic approach, and separate governance from management. COBIT 2019 is the current version.
- **ITIL:** Best practices for IT service management.
- **PCI DSS:** Contractual standard for payment card data, with 12 main requirements.

## Laws and privacy

**Types of law**

| Type | Covers |
|---|---|
| **Criminal** | Crimes against society. Penalties include prison |
| **Civil** | Disputes between individuals or organizations, such as contracts. Includes tort law, which covers harm caused by wrongful acts |
| **Administrative (regulatory)** | Rules set by government agencies |

**United States**

| Law | Covers |
|---|---|
| **CFAA** | First major US cybercrime law. Covers unauthorized access and spreading malicious code |
| **Federal Sentencing Guidelines** | Punishment guidelines that formalized the prudent person rule for executives |
| **FISMA** | Security programs for federal agencies and their contractors |
| **Privacy Act of 1974** | How federal agencies use personal information, with exceptions such as the census and law enforcement |
| **Fourth Amendment** | Protection against unreasonable search and seizure |
| **HIPAA / HITECH** | Health information. HITECH added breach notification and extended duties to business associates |
| **GLBA** | Financial institutions |
| **COPPA** | Online data of children under 13 |
| **ECPA** | Electronic communications |
| **CALEA** | Requires carriers to support lawful wiretaps |
| **DMCA** | Digital copyright and anti-circumvention |
| **ITAR / EAR** | Export of defense items (ITAR) and dual-use items (EAR). Restricted countries change, so check the current lists |

**International**

- **GDPR:** EU data protection law. Restricts transfers of personal data outside the EU without adequate safeguards.
- **EU-US Data Privacy Framework (2023):** Current mechanism for EU-US transfers. It replaced Privacy Shield, which the EU's top court struck down in 2020. A legal challenge to it was still pending in late 2026.
- **OECD Privacy Guidelines:** Principles for personal data that crosses borders.
- **PIPEDA:** Canadian law on how private organizations handle personal information.

**Consent**

- **Opt-in:** Data is not shared unless the user agrees.
- **Opt-out:** Data is shared unless the user acts to prevent it.

**Incident vs. breach**

- **Security incident:** An event that harms security posture or may lead to disclosure.
- **Data breach:** An event that results in disclosure of sensitive information.

## Intellectual property and licensing

| Type | Protects |
|---|---|
| **Copyright** | Original works such as art, music, literature, and source code |
| **Trademark** | Brand identity: words, slogans, and logos |
| **Patent** | Inventions, for a limited time |
| **Trade secret** | Confidential business information, protected by keeping it secret |

**Trademark problems**

- **Dilution:** A trademark becomes used as a generic term.
- **Cybersquatting:** Registering a domain that infringes on someone else's trademark.
- **Typosquatting:** Registering a common misspelling of a domain.

**Licensing**

- **License types:** Contractual, shrink-wrap, click-through, and cloud services.
- **End-user license agreement (EULA):** States what users may and may not do with software.
- **Digital rights management (DRM):** Technology that lets content owners control use of digital media.

## Business continuity planning

Recovery sites, backups, and plan testing are in [Domain 7](07-security-operations.md#business-continuity-and-disaster-recovery).

| | BCP | DRP |
|---|---|---|
| **Focus** | The whole business | IT systems and infrastructure |
| **Goal** | Keep critical functions running | Restore technology after a disaster |
| **Level** | Strategic | Tactical |

**Goals of business continuity management:** Safety of people, minimizing damage, and survival of the business. People always come first.

**Business impact analysis (BIA)** identifies critical processes and the impact of losing them. It uses both quantitative and qualitative evaluation. Steps:

1. Determine business processes and recovery criticality.
2. Identify resource requirements.
3. Identify recovery priorities.

**BCP project steps:** Project scope and planning, BIA, continuity planning, approval and implementation.

**NIST SP 800-34 contingency planning steps**

1. Develop the contingency planning policy statement.
2. Conduct the BIA.
3. Identify preventive controls.
4. Create contingency strategies.
5. Develop an information system contingency plan.
6. Ensure plan testing, training, and exercises.
7. Ensure plan maintenance.

## Personnel and third parties

- **Nondisclosure agreement (NDA):** Protects confidential information.
- **Noncompete agreement (NCA):** Limits working for a competitor. Usually specifies duration, geography, and job type. Enforceability varies by location.
- **Onboarding:** Orients new hires to policies and collects required agreements.
- **Service level requirements (SLR):** What the customer needs from a service: descriptions, targets, and mutual responsibilities.
- **Service level agreement (SLA):** The contract that commits a provider to performance levels, often with penalties.
- **Statement of work (SOW):** Tasks and deliverables a supplier will provide.

---

[Home](../README.md) | [Next: Asset Security](02-asset-security.md)
