# Exam Strategy

[Home](../README.md)

**Contents:** [The CISSP mindset](#the-cissp-mindset) · [Memory aids](#memory-aids) · [Commonly confused terms](#commonly-confused-terms) · [Formulas](#formulas)

---

## The CISSP mindset

The exam wants you to think like a manager who makes sure the right processes are in place *before* anyone acts or buys something.

1. **You are a risk advisor.** Do not jump straight to fixing the problem.
2. **Senior management is ultimately responsible for security.**
3. **The value of the asset decides how much security is enough.**
4. **Every decision starts with risk management**, and risk management starts with identifying and valuing assets.
5. **Think about the end goal.** What solves the problem for the long term? Often that is policy.
6. **Security transcends technology.** Be wary of purely technical answers.
7. **Human safety always comes first.**
8. **Stay out of the weeds.** Choose the answer that covers the whole question.
9. **Build security in from the start** instead of adding it later.
10. **Use layered defense.**

## Memory aids

| Topic | Mnemonic | Stands for |
|---|---|---|
| **RMF steps** | People Can See I Am Always Monitoring | Prepare, Categorize, Select, Implement, Assess, Authorize, Monitor |
| **Incident response** | DRMRRRL | Detection, Response, Mitigation, Reporting, Recovery, Remediation, Lessons learned |
| **Change management** | Radical Reasons Always Turn Serious Damage | Request, Review, Approve, Test, Schedule, Document |
| **Software development** | Real Developers Ideas Take Effort | Requirements, Design, Implementation, Testing, Evolution |
| **Syslog levels 0 to 7** | Everyone Always Carries Ecstatic, Worrisome, Noisy, Indecisive Devils | Emergency, Alert, Critical, Error, Warning, Notice, Informational, Debug |
| **Bell-LaPadula** | No Running Under Nets With Dingos | No Read Up, No Write Down |
| **STRIDE** | | Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege |
| **DREAD** | | Damage, Reproducibility, Exploitability, Affected users, Discoverability |

## Commonly confused terms

| Pair | The difference |
|---|---|
| **Due diligence / due care** | Research beforehand / reasonable action afterward |
| **Accountability / responsibility** | Owns the outcome and cannot be delegated / does the work |
| **BCP / DRP** | Whole business, strategic / IT recovery, tactical |
| **RPO / RTO** | How much data you can lose / how quickly you must recover |
| **RTO / MTD** | Your target / the longest the business can survive |
| **Certification / accreditation** | Technical evaluation / management acceptance |
| **Verification / validation** | Built the product right / built the right product |
| **Confusion / diffusion** | Hides the key relationship / spreads the plaintext |
| **Aggregation / inference** | Collecting pieces / deducing an answer |
| **Type 1 / Type 2 biometric error** | False rejection / false acceptance (worse) |
| **SOC Type 1 / Type 2** | Point in time / over a period |
| **KPI / KRI** | Past performance / future risk |
| **Threat / vulnerability** | Could cause harm / the weakness it uses |
| **Least privilege / need to know** | Limits rights and actions / limits information |
| **Separation of duties / dual control** | Different people do different steps / two people act together |
| **RADIUS / TACACS+** | UDP, encrypts the password only / TCP, encrypts the whole payload |
| **AH / ESP** | Integrity only / adds confidentiality |
| **Transport / tunnel mode** | Original IP header stays / entire packet is wrapped |
| **OAuth / OpenID Connect** | Authorization / authentication |
| **XSS / CSRF** | Attacks the user's browser / uses the browser to attack the site |
| **SAST / DAST** | Source code, not running / running application |
| **Smurf / fraggle** | ICMP / UDP |
| **Reference monitor / security kernel** | The concept / the implementation |
| **EOL / EOS** | No longer sold / no longer supported |
| **Meet-in-the-middle / man-in-the-middle** | Attack on double encryption / interception between two parties |
| **SDLC (software) / SDLC (network)** | Software development life cycle / Synchronous Data Link Control |
| **HSM / HSM** | Hardware security module / hierarchical storage management |
| **MAC / MAC / MAC** | Mandatory access control / message authentication code / media access control address |

## Formulas

| Formula | |
|---|---|
| Risk | Threat × Vulnerability |
| Total risk | Threats × Vulnerabilities × Asset value |
| Residual risk | Total risk − Controls gap |
| SLE | AV × EF |
| ALE | SLE × ARO |
| Safeguard value | ALE before − ALE after − Annual cost of safeguard |
| Recovery limit | RTO + WRT ≤ MTD |
| Symmetric keys for *n* users | n(n − 1) / 2 |
| Asymmetric keys for *n* users | 2n |

---

[Home](../README.md)
