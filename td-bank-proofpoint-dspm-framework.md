# Proofpoint DSPM Unified Implementation Framework (TD Bank)

To ensure a successful and compliant deployment of Proofpoint Data Security Posture Management (DSPM) across TD Bank's hybrid cloud, on-premises storage, and email infrastructure, the extracted requirements have been categorized and structured into senior-management-ready tables. This framework aligns your core data discovery capabilities with TD Bank’s active deployment schedules, resource constraints, and operational standards.

---

## 1. Business Requirements (BR / BRD)
These requirements define the strategic objectives, risk boundaries, and governance protocols of the Proofpoint cybersecurity program.

| Requirement ID | Requirement Name | Business Requirement & Scenario | Business Value & Operational Goal |
| :--- | :--- | :--- | :--- |
| **BR-01** | Email Sensitive Disclosure | Protect sensitive information from unauthorized disclosure through email transport channels. | Prevents accidental or malicious leaks of customer or financial data via outbound email payloads. |
| **BR-02** | Accidental Exfiltration | Prevent accidental or malicious data exfiltration via corporate communication channels. | Enforces strict outbound DLP policy triggers across all corporate messages and attachments. |
| **BR-03** | Centralized Security | Provide centralized email security enforcement by routing all enterprise traffic through approved gateways. | Ensures comprehensive coverage and standardized policy application across all business lines. |
| **BR-04** | Email Gateway Modernization | Modernize email routing infrastructure and systematically eliminate reliance on legacy email gateways. | Reduces legacy technical debt and centralizes messaging transit rules under Proofpoint. |
| **BR-05** | Credential Handling Security | Ensure highly secure handling and rotation of credentials used by email and storage security components. | Eliminates hardcoded credentials, protecting system service accounts from compromise. |
| **BR-06** | Telemetry and Event Monitoring | Enable end-to-end visibility into email security activity, scanner status, and DLP events. | Centralizes threat telemetry to support real-time operational oversight and audit compliance. |
| **BR-07** | Identity-Linked Security | Link email, endpoint, and repository DLP detections directly with enterprise identity directories. | Shifts data defense boundaries from hardware device tracking to dynamic, human-centric security context. |
| **BR-08** | Cloud Repositories DLP | Protect cloud-hosted repositories and Azure-based storage/compute resources from data leakage. | Extends threat protection directly to cloud-native database and storage architectures. |
| **BR-09** | On-Premises Repositories DLP | Protect on-premises workloads, local storage systems, and shared folders from unauthorized data exposure. | Assures uniform security posture rules are maintained across legacy hybrid footprints. |
| **BR-10** | Consistent Hybrid DLP | Support standard hybrid-cloud DLP operations with common detection logic on-premises and in cloud spaces. | Standardizes classification rules, reducing policy drift between Azure and local infrastructure. |
| **BR-11** | Collaboration Integrations | Provide secure email integrations with SharePoint and related enterprise collaboration repositories. | Scans and monitors internal collaboration content that may be emailed externally. |
| **BR-15** | Compliance Governance Track | Maintain auditability, technical risk tracking, and status documentation for security controls. | Tracks program blockers, approvals, and compliance gaps through approved enterprise PMO processes. |
| **BR-16** | Scanner Behavior Governance | Ensure the deployment of secure scanner policies that strictly align with corporate risk models. | Controls scanner scanning scope to prevent unauthorized administrative overhead. |
| **BR-17** | Controlled Policy Migration | Provide a controlled, automated pathway to migrate DLP configurations across distinct environments. | Promotes validated policies from Development and Test environments into Production without manual re-keying. |
| **BR-19** | Control Validation | Validate email, storage, and cloud security controls before final production enablement. | Requires multi-environment validation (testing, scanner trials, detector simulation) to prevent false-positives. |
| **BR-20** | Scope Duplication Control | Audit, identify, and remove duplicate or unnecessary scanner policies to avoid scope duplication. | Streamlines administrative complexity by canceling or retiring tickets that match native DPSPM capabilities. |
| **BR-21** | Scanner Integration Plan | Plan and track integrations by target platform (e.g., CyberArk, AD, SharePoint) and prerequisite status. | Ensures engineering teams resolve firewall, credential, and environmental blocks in a structured sequence. |
| **BRD-001** | SharePoint Automation | Establish an automated mechanism to extract SharePoint Data at Risk (DAR) and Tenant Risk Threat (TRT) data. | Eliminates manual compliance reviews by feeding risk alerts directly to downstream automation engines. |
| **BRD-004** | DAR / TRT Segregation | Separate SharePoint risk findings into DAR Remediation and TRT Attestation workflows based on exposure. | Directs high-severity public exposures to remediation queues, and minor risks to owner verification queues. |

---

## 2. Technical & Functional Requirements (TR / FR)
These requirements detail the specific capabilities, logic engines, and protocols executed by the scanner.

| Requirement ID | Technical / Functional Requirement | Technical Implementation | Status / Source Mapping |
| :--- | :--- | :--- | :--- |
| **FR-01** | Inspect email contents and file attachments for sensitive records. | Deploy integrated DSPM and email gateway DLP scanner configurations. | **Operational** |
| **FR-02** | Apply outbound DLP rules dynamically. | Configure Proofpoint DLP enforcement rules and custom detector mappings. | **Operational** |
| **FR-03** | Route email via centralized infrastructure. | Integrate enterprise email relay routing services directly with Proofpoint. | **In-Progress** |
| **FR-04** | Migrate traffic away from legacy gateways. | Configure and test App Relay integrations and mail-flow migration scripts. | **Migration Phase** |
| **FR-01 (NAS)** | Mount and scan Windows-based SMB network storage shares. | Ensure primary scanner engine successfully connects to and scans target SMB volumes. | **Active Capability** |
| **FR-02 (NAS)** | Expand scanning capabilities to Linux application storage. | Roadmap the support for mounting and scanning Linux-based NFS protocols. | **Roadmapped (Q3)** |
| **FR-03 (NAS)** | Enable scanning coverage across lower environments. | Ensure scanning engines are capable of accessing and analyzing Dev, PAT, and Prod spaces. | **Active Capability** |
| **FR-04 (NAS)** | Recognize and prioritize volumes by metadata classification. | Identify and prioritize files residing on volumes marked "Confidential" provisioned after 2024. | **Active Capability** |
| **FR-05 (NAS)** | Parse capacity and infrastructure metadata via volume naming. | Automate scanning parser to extract Protocol ('S' for SMB, 'N' for NFS) and Env ('PR' for Prod, 'DVD' for Dev). | **Active Capability** |
| **FR-007.1** | Surface custom endpoint/DLP detectors within central DPSPM scans. | Configure custom DLP classifiers marked for DPSPM data-store evaluation to appear in central results. | **Operational** |
| **FR-007.2** | Diagnose and verify visibility of custom Detector configurations. | Check if missing "Detectors" tab under Scan Config is a configuration error or tenant toggle limitation. | **Operational Diagnostics** |
| **FR-007.3** | Submit enablement request to expose custom detector features. | Coordinate with vendor/support to activate the tenant-level toggle for the custom Detectors tab. | **Operational Process** |
| **MIP Scan** | Read Microsoft Information Protection metadata generated attributes. | Proofpoint detectors inspect file payloads and match exact/keyword values against `MSIP_Label_`, `MSIP_Label_GUID`, and `MSIP_Label_Name`. | **Active Capability** |
| **EDM Manage** | Streamline Exact Data Match (EDM) detector administration workflows. | Transition from complex, error-prone 3+ manual steps to automated scripting and centralized policy updates. | **Operational** |
| **EDM Lifecycle**| Safely retire obsolete or outdated detector configurations. | Programmatically verify that retired detectors are not currently referenced by active corporate DLP rules. | **Operational Governance** |

---

## 3. Integration Requirements
These requirements govern the system connections, APIs, and directory systems within the TD Bank ecosystem.

| Integration Target | Requirement Details & API Mapping | Technical Implementation / Prerequisite | Ownership / Status |
| :--- | :--- | :--- | :--- |
| **SharePoint API Pipeline** | Connect via APIs to extract file, folder, and site-level risk configurations securely. | Implement field mapping (e.g., `api_field_mapping.md`), separating DAR (PUBLIC / ORG_WIDE) from TRT (PRIVATE / EXTERNAL). | **High Priority / Reference Built** |
| **Splunk Integration** | Route platform operational logs and scanner event telemetry into central monitoring platforms. | Direct scanning infrastructure and agent telemetry to Splunk API receivers. | **Active Integration (TR-06)** |
| **Active Directory / Entra ID** | Correlate detected files, broad permissions, and DLP alerts with corporate identity systems. | Map user directory values to alerts, ensuring rules apply to human identities rather than local endpoints. | **In-Progress (TR-021.3) / Firewall pending for PAT** |
| **CyberArk API** | Programmatically retrieve, manage, and rotate administrative credentials used by scanners. | Integrate scanning automations directly with CyberArk credential storage APIs. | **Scheduled (TR-021.1) / Start in 2-3 weeks (Jury/Jeremie)** |
| **Host Security Whitelisting** | Prevent host-level resource contention, processor blocking, or agent service termination. | Whitelist Proofpoint scanning and endpoint agents in Defender, CrowdStrike, Netskope, and Symantec environments. | **Mandatory Pre-Deployment (TR-14)** |
| **Azure Subscriptions** | De-conflate subscription acquisition from application registration parameters. | Submit a distinct Azure subscription request ticket; track AD app-registration ticket separately. | **Active Status (TR-018.1 / Kevin follow-up)** |

---

## 4. Non-Functional & Architectural Requirements (NFRs)
These parameters establish the performance thresholds, capacity workarounds, security boundaries, and exclusions.

*   **Geographic Data Residency & Sovereignty (GDPR):** The scanning system must identify and alert administrators when files containing sensitive customer records reside in unapproved cloud-hosting regions, maintaining strict alignment with GDPR data localization rules.
*   **Localized Scanner Topology:** Scanners must be deployed as containerized services geographically adjacent to target datastores to minimize network round-trip times and eliminate bandwidth saturation.
*   **Active-Active Storage Load Balancing:** The scanning deployment must directly integrate with TD Bank's active-active NAS clustering models, distributing workloads across Backup Data Center (BDC) and Security Operations Center (SOC) environments.
*   **DRNY4 Capacity Deficit Workaround:** Because the Disaster Recovery New York (DRNY4) datacenter has zero compute and storage space available, specialized capacity planning and load-mitigation controls must be implemented to safely span Canadian and US footprints.
*   **Data Masking and Privacy Limits:** To prevent PII/PCI leakage, unmasked sensitive payloads are never written to downstream outputs. Instead, Proofpoint APIs must map findings strictly into a masked format or a summary-level value in the `Identified Content` field.
*   **Exact Data Match (EDM) Performance & Scale SLA:**
    *   *Throughput Benchmark:* The database processing and hashing engine processes approximately **10,000 database rows in 2 minutes**.
    *   *SLA Scale Projection:* Ingesting a standard production-grade database containing **700,000 rows requires approximately 2.5 hours** of continuous hashing.
    *   *Robustness Fail-Safe:* The pipeline must gracefully process daily and monthly files containing millions of cells, ignoring empty or null fields within these massive files without throwing exceptions or failing.
*   **Scope Exclusions (Save Scanner Compute):** Backup volumes and snapshots designated for 7-year Long Term Retention (LTR) are strictly excluded from scanning operations, as immutable storage blocks cannot be remediated.

---

## 5. Unified Enterprise Glossary

| Term | Definition & Context within TD Bank |
| :--- | :--- |
| **DPSPM / DSPM** | **Data Security Posture Management**: Agentless and platform-integrated security tooling used to scan, discover, classify, and remediate data risks across hybrid and multi-cloud repositories. |
| **DAR** | **Data at Risk**: The SharePoint-specific categorization identifying widely exposed files or directories (e.g., set to PUBLIC or ORG_WIDE sharing). |
| **TRT** | **Trust and Risk Tool**: The SharePoint-specific categorization identifying files that require individual validation or attestation from the data owner (e.g., set to PRIVATE or EXTERNAL). |
| **EDM** | **Exact Data Match**: A highly accurate classification mechanism that uses hashed records of structured databases (millions of cells) to match data stores without risking PII exposure. |
| **MIP** | **Microsoft Information Protection**: Microsoft's classification scheme; scanned by Proofpoint detectors to identify metadata labels (`MSIP_Label_Name`, etc.). |
| **LTR** | **Long Term Retention**: Multi-year (typically 7 years) disk-to-disk or snapshot backups; excluded from active scanner compute pools because they are read-only and non-remediable. |
| **OOS** | **Out of Scope**: Explicitly defined data domains or processes that are excluded from platform operations to optimize system resources. |
| **PAT** | **Pre-Production / Acceptance Testing**: The TD Bank lower environment used to test integrations (requires firewall and PC RM reports before enablement). |
| **BDC / SOC** | **Backup Data Center / Security Operations Center**: TD Bank's primary geographic zones where active-active storage clusters are hosted and load-balanced. |
| **DRNY4** | **New York Disaster Recovery Datacenter**: A high-restriction deployment zone suffering from severe local compute and storage deficits, requiring specialized scanner planning. |
| **App Relay** | **Application Relay**: The mail-flow configuration pattern used to systematically route email transport traffic away from legacy gateways directly to Proofpoint. |
| **TD Identity Directory**| **Identity and Access Directory Integration**: Enforces that data protection rules correlate with physical human identities (from Active Directory / Entra ID) rather than local hardware endpoints. |
