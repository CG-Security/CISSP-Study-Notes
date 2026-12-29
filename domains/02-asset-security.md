# Domain 2: Asset Security

[Previous: Security and Risk Management](01-security-and-risk-management.md) | [Home](../README.md) | [Next: Security Architecture and Engineering](03-security-architecture-and-engineering.md)

**Contents:** [Data life cycle](#data-life-cycle) · [Classification](#classification) · [Data roles](#data-roles) · [Marking and labeling](#marking-and-labeling) · [Protecting data](#protecting-data) · [Scoping and tailoring](#scoping-and-tailoring) · [Retention and destruction](#retention-and-destruction) · [Asset end of life](#asset-end-of-life)

---

## Data life cycle

Create → Classify → Store → Use → Archive → Destroy

## Classification

| Government | Private sector |
|---|---|
| Top Secret | Confidential / Proprietary |
| Secret | Private |
| Confidential | Sensitive |
| Unclassified | Public |

Rows run from most to least sensitive. They are not exact equivalents, and private-sector labels vary by organization.

## Data roles

| Role | Responsibility |
|---|---|
| **Data owner** | Usually senior management. Accountable for the data and sets its classification. Can delegate tasks, but not accountability |
| **Data custodian** | Usually IT. Handles day-to-day protection such as backups and access controls. Does not decide which controls are needed |
| **Data steward** | Business responsibility: metadata, data quality, governance |
| **Data administrator** | Grants appropriate access to personnel |
| **Asset / system owner** | Owns the system that processes the data, and its security plan |
| **Business / mission owner** | Owns the business process. May overlap with the system owner |
| **User** | Accesses data to do their work |

**GDPR roles**

- **Data subject:** The person the data is about.
- **Data controller:** Decides why and how personal data is processed. Accountable for it.
- **Data processor:** Processes data only on behalf of the controller. *Example: a payroll provider or a cloud provider.*

## Marking and labeling

- **Security marking:** Human-readable security attributes, such as a "Confidential" stamp.
- **Security labeling:** Security attributes attached to data structures inside a system, which the system can enforce.

## Protecting data

| Technique | What it does | Reversible? |
|---|---|---|
| **Anonymization** | Removes identifying data so the person cannot be identified | No |
| **Pseudonymization** | Replaces identifiers with aliases | Yes, with the mapping |
| **Tokenization** | Replaces sensitive data with a meaningless token | Yes, through the token vault |
| **Obfuscation** | Makes data hard to read or understand | Depends on the method |

**Data states:** At rest, in transit, and in use.

**The Vs of big data:** Volume (scale), velocity (speed), variety (forms), and variability (inconsistency). Veracity and value are often added.

**Aggregation and inference**

- **Aggregation:** Collecting less sensitive pieces that together become sensitive.
- **Inference:** Deducing sensitive information from less sensitive information.

Prevention is covered in [Domain 8](08-software-development-security.md#databases).

## Scoping and tailoring

- **Scoping:** Removing baseline controls that do not apply. *Example: no wireless equipment means wireless controls are out of scope.*
- **Tailoring:** Adjusting the remaining controls to fit the organization, including compensating controls. Scoping is part of tailoring.

## Retention and destruction

**Data remanence** is data that remains on media after deletion.

| Method (NIST SP 800-88) | Protects against |
|---|---|
| **Clear** | Simple recovery tools. Overwriting |
| **Purge** | Laboratory recovery. Degaussing magnetic media, block erase, cryptographic erase |
| **Destroy** | Everything. Shredding, incineration, disintegration |

- Degaussing does not work on SSDs or optical media.
- **Cryptographic erase** destroys the encryption key, which makes encrypted data unreadable.
- Revision 2 (September 2025) focuses on running a sanitization program and points to IEEE 2883 for technique details.

**Space on a disk**

- **Allocated space:** Marked as holding active data.
- **Unallocated space:** Not marked as active. Deleted files may still be here.
- **Slack space:** Leftover space in a cluster after the end of a file.
- **Bad sectors:** Areas with physical defects. Attackers can also mark good sectors as bad to hide data.

## Asset end of life

- **End of life (EOL):** The vendor no longer sells the product.
- **End of support (EOS):** The vendor no longer supports or patches the product. This is the greater security risk.

---

[Previous: Security and Risk Management](01-security-and-risk-management.md) | [Home](../README.md) | [Next: Security Architecture and Engineering](03-security-architecture-and-engineering.md)
