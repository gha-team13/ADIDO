# Quest Enterprise Reporter (ADQER)
## System Requirements & Architectural Specification (FND-59999)

**Document Version:** v1.0  
**Status:** Approved for Implementation & Testing  
**Target Audience:** Systems Engineers, Network Security Architects, IAM Engineers, and QA/Testing Teams  

---

## 1. Document Overview & Context
This specification outlines the technical, security, and integration requirements for the deployment of the **Quest Enterprise Reporter** suite (Enterprise Application Registry Code: **ADQER**). This initiative is executed under the project charter **FND-59999**, specifically targeting items 6 and 7 of a critical, 9-part regulatory audit finding regarding Active Directory (AD) group nesting visibility and long-term lifecycle maintenance.

The primary objective of this architecture is to replace unsupportable, legacy in-house extraction scripts with a robust, vendor-supported Commercial Off-The-Shelf (COTS) solution. This new architecture isolates the heavy query loads of deep nested group evaluations from live production domain controllers, storing extracted configurations in an offline SQL database to allow safe, scalable access governance auditing.

---

## 2. Business Requirements (BR)

### BR-01: Regulatory Audit Compliance (FND-59999)
*   **Requirement:** The solution must provide clear, automated, and sustainable visibility into complex, multi-level Active Directory nested group memberships.
*   **Compliance Deadline:** Sustainable, production-grade evidence of AD nested group hygiene must be compiled and submitted to internal/external auditors by **July 2027**.
*   **Success Criteria:** Provide consistent historical reporting that proves ongoing visibility, updated status, operational sustainability, and automated lifecycle maintenance of nested groups.

### BR-02: Elimination of Technical Debt
*   **Requirement:** Decommission all legacy, home-grown PowerShell/LDAP extraction scripts.
*   **Rationale:** Legacy scripts fail modern secure code reviews, lack vendor backing, consume high engineering overhead to maintain, and are prone to unmitigated execution failures.

### BR-03: Democratic Access to Governance Data
*   **Requirement:** Enable safe, self-service consumption of permission and membership data for partner business units without giving them direct administrative rights to Active Directory or database zones.
*   **Primary Consumers:** 
    *   **Asset Management Hub (AMH):** For software and hardware licensing compliance.
    *   **Employee Enablement:** For user provisioning and group membership drift audits.

### BR-04: Protection of Production Infrastructure Performance
*   **Requirement:** Eliminate direct, real-time querying of Active Directory Domain Controllers for complex group calculations during core business hours.
*   **Rationale:** Running raw, deep-nested LDAP queries against live production Domain Controllers during the proof-of-concept (POC) resulted in massive **12 to 15-hour execution runs**, risking directory throttling and authentication latency for standard business transactions.

---

## 3. Functional Requirements (FR)

### FR-01: Automated Directory Discovery Scheduling
*   **Requirement:** The system must execute automated discovery tasks to scan targeted Active Directory forests and domains.
*   **Frequency:** Configurable on a periodic basis (e.g., daily, weekly, or monthly) scheduled during designated off-peak maintenance windows.
*   **Target Scope:** The on-premises **TD Global Forest**, specifically including the following active directory domains:
    *   `TDBFG` (Primary global forest domain)
    *   `TDSecurities`
    *   `RNET`
    *   `BKNG`
    *   `MelocheMonnex` (MMI)

### FR-02: Relational Data Extraction Boundaries (Data Minimization)
*   **Requirement:** The discovery process must only extract relational group and group-membership configurations.
*   **Constraint:** The discovery nodes must **strictly exclude** highly sensitive credentials, password hashes, user credentials, or ACF2 IDs. This limits the data classification of the offline SQL repository to **"Confidential"** rather than "Restricted".

### FR-03: On-Demand and Scheduled Reporting Engine
*   **Requirement:** Authorized administrators must be able to design, save, and execute reports on on-premises AD objects, permissions, Organizational Units (OUs), Group Policy Objects (GPOs), and domain trusts.
*   **Interface:** Users must access this engine via the **Report Manager thick client GUI** installed on administrative workstations.

### FR-04: Flat-File Export and Staging
*   **Requirement:** The Report Manager must support formatting and exporting query results into structured flat-file formats.
*   **Supported Formats:** **CSV, HTML, and PDF**.
*   **Delivery Route:** Automatically dump generated files to secure, designated file-staging directories on the local server or network share.

### FR-05: Administrative Permission Actionability
*   **Requirement:** The reporting system must integrate with **Security Explorer** to bridge the gap between audit visibility and active remediation.
*   **Action:** Administrators must have the capability to modify or revoke NTFS, share, and Active Directory object permissions directly from the reporting interface, avoiding the need to pivot across multiple management consoles.

---

## 4. Integration Requirements (IR)

### IR-01: TIBCO Identity Integration Broker
*   **Requirement:** Integrate the centralized ADQER database with the standard enterprise **TIBCO integration middleware**.
*   **Workflow:**
    1.  TIBCO queries the offline SQL database to detect group delta changes.
    2.  TIBCO transforms relational database group tables into standardized **SCIM or JSON API payloads**.
    3.  TIBCO securely forwards the event-driven payloads to the destination cloud-native identity provider.
*   **Throttling:** TIBCO must queue and throttle the delivery stream to respect the API rate limits of the cloud platform, preventing dropped packets or service lockouts during large weekend directory runs.

### IR-02: Cloud IAM on Demand Access Enforcement
*   **Requirement:** Feed TIBCO's normalized API payloads into the **Cloud IAM on Demand** platform (e.g., Entra ID, Okta, or Ping Identity).
*   **Objective:** Translate legacy on-premises AD nested groups into modern, cloud-native Role-Based Access Control (RBAC) policies to automate SaaS application provisioning and deprovisioning workflows.

### IR-03: Power BI Analytics Dashboard Ingestion
*   **Requirement:** Provide automated ingestion routes to transfer exported scheduled CSV reports into **Power BI**.
*   **Objective:** Power BI will render interactive graphical dashboards (illustrating group membership counts, nested hierarchy depth, and operating system distributions) for consumption by AMH and Employee Enablement teams.
*   **Security Control:** By using file-based ingestion (CSV to Power BI), business partners consume rich analytics without requiring direct database access, isolating the secure SQL database zone.

### IR-04: Splunk SIEM Operational & Audit Monitoring
*   **Requirement:** Forward operational and security logs from the ADQER infrastructure to the enterprise **Splunk** cluster using local Splunk Universal Forwarders.
*   **Dedicated Index:** All logs must route to a specific audit index: `idx_iam_discovery`.
*   **Scope of Ingestion:** Ingest system event logs, job execution statuses (including failures and timeouts), SQL transaction logs, and administrative modifications.
*   **Alerting Triggers:** Splunk must be configured to generate high-priority security alerts for:
    *   *Anomalous Group Membership Spikes:* Sudden addition/removal of a high volume of users in a single discovery run.
    *   *Unauthorized Scope Modifications:* Changes to discovery schedules or scan boundaries made outside of approved change-management windows.
    *   *Credential Abuse:* Access attempts using ADQER Service Accounts/Alternate Credentials from unapproved source IPs.

### IR-05: CyberArk Privileged Access Management (PAM)
*   **Requirement:** All background ADQER server service accounts and domain scan accounts must be registered, rotated, and checked out dynamically using the standard enterprise **CyberArk** platform.
*   **Credential Protocol:** Interactive administrator logins to the servers hosting the ADQER applications must be brokered and logged exclusively via CyberArk jump servers.

---

## 5. Non-Functional Requirements (NFR)

### Security (SEC)
*   **NFR-SEC-01: Authentication Assurance Level 2 (AAL2):** Administrative access to the Report Manager thick client GUI must enforce AAL2 compliance. Users must authenticate using Multi-Factor Authentication (MFA) or hardware-tied Windows Hello for Business.
*   **NFR-SEC-02: Strategic Network Isolation:** 
    *   The ADQER application servers (Primary Discovery Manager and Collection Nodes) must sit securely within the standard enterprise **App Zone**.
    *   The centralized backend database must sit securely within the dedicated **Database Zone**.
    *   Application components are strictly prohibited from residing in the highly restricted **Core Services Zone** where the live AD Domain Controllers are hosted.
*   **NFR-SEC-03: Data-At-Rest Encryption:** Based on the upcoming Threat and Risk Assessment (TARA) with the Business Information Security Officer (BISO), if required, the backend SQL Server must run SQL Transparent Data Encryption (TDE) to secure the relational database.
*   **NFR-SEC-04: Endpoint Detection & Response (EDR) Whitelisting:** Because the automated, deep-nested Active Directory scanning queries closely resemble the network reconnaissance behaviors of a threat actor, localized collection node executables, their designated Alternate Credentials, and high-volume LDAP/RPC/WMI querying patterns must have behavioral and heuristic exclusion rules applied in the corporate EDR/Antivirus systems. This prevents active blocks or false-positive Security Operations Center (SOC) alerts.

### Availability & Disaster Recovery (AV / DR)
*   **NFR-AV-01: Cost-Effective "Best Effort" DR Model:** Rather than deploying expensive active-active SQL Server clustering, the system relies on standard VMware virtual machine replication and manual recovery.
*   **NFR-AV-02: VMware Hypervisor Auto-Reboot:** In the event of a physical server hardware failure, the system relies on the VMware hypervisor to automatically reboot and spin the virtual machines back up on surviving physical hardware nodes.
*   **NFR-AV-03: SQL Database Portability and Encryption Key Recovery:**
    *   During the initial installation, a unique database encryption key must be generated and immediately saved in the enterprise secure password vault.
    *   In a catastrophic server failure, database portability allows a newly deployed instance of the ADQER Manager to instantly link back and read the surviving SQL Server database by applying this vaulted encryption key.
*   **NFR-AV-04: Active-Passive DR Replication:** Replicate the core application servers to a secondary disaster recovery site (utilizing VMware Site Recovery Manager).
*   **NFR-AV-05: Redundant Site Load Distribution:** Distribute remote scanning nodes across Site A (Primary) and Site B (Secondary). If Site A goes down, scanning tasks must automatically route and execute through surviving nodes in Site B.
*   **NFR-AV-06: Infrastructure Scaling Footprint:** The disaster recovery architecture must allocate a total scaling capacity of up to **18 servers** (averaging approximately **6 servers per environment** across lower, production, and DR tiers) to allow risk-based resource scaling across domains during failovers.

### Performance & Scalability (PER)
*   **NFR-PER-01: Off-Peak Scan Isolation:** Active Directory discovery tasks must be strictly scheduled during off-peak operational hours to guarantee that production directory lookup latency remains entirely unaffected.
*   **NFR-PER-02: Distributed Query Clustering (Node-Manager Splitting):** To prevent network performance degradation over WAN links, the system must utilize remote, localized collection nodes deployed in proximity to target domains. The primary manager coordinates execution, but localized nodes run queries within local domains and aggregate results before transmitting compressed relational tables back to the central database.

---

## 6. Glossary

*   **ADQER:** The official enterprise application registry code assigned to the Quest Enterprise Reporter suite.
*   **AAL2 (Authentication Assurance Level 2):** A security standard requiring multi-factor authentication or cryptographic keys (such as hardware tokens or Windows Hello for Business) to prove user identity.
*   **Alternate Credentials:** Managed domain-user accounts with read-only AD rights checked out via CyberArk to perform automated directory scans without using interactive admin accounts.
*   **App Zone:** The standard enterprise internal network segment where business application servers are hosted, isolated from the core security layers.
*   **AMH (Asset Management Hub):** A downstream enterprise business unit that consumes permissions and group data to audit and verify software licensing compliance.
*   **BISO:** Business Information Security Officer.
*   **COTS (Commercial Off-The-Shelf):** Standard, vendor-supported software products purchased and integrated into the enterprise ecosystem, replacing custom in-house code.
*   **Core Services Zone:** A highly secured internal network segment reserved specifically for critical enterprise infrastructure directory assets, such as Active Directory Domain Controllers.
*   **DCJ (Digital Crown Jewel):** Assets classified as critical to the survival and basic security of the enterprise. Active Directory is designated as a DCJ, mandating strict access controls.
*   **EDR (Endpoint Detection & Response):** Heuristic and behavior-based antivirus monitoring platforms that detect, flag, and block malicious system activity.
*   **FND-59999:** The unique identifier of the critical regulatory audit finding driving the ADQER remediation project.
*   **GPO (Group Policy Object):** A collection of active directory configuration settings that define what a system looks like and how it behaves for a defined group of users or computers.
*   **SCIM (System for Cross-domain Identity Management):** An open standard protocol that automates user and group identity exchanges across distinct identity domains and cloud applications.
*   **TARA (Threat and Risk Assessment):** A formal security evaluation conducted in partnership with the BISO to identify, measure, and mitigate security threats to newly deployed systems.
*   **TIBCO:** The enterprise middleware integration broker used to query, translate, and securely throttle AD database deltas into API streams.
