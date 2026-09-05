# Quest Enterprise Reporter (ADQER)
## System Requirements & Architectural Specification (FND-59999)

**Document Version:** v1.6  
**Status:** Approved for ARB Submission  
**Target Audience:** Systems Engineers, Network Security Architects, IAM Engineers, Governance Risk & Compliance (GRC) Teams, and QA/Testing Teams  

---

## 1. Document Overview & Context
This specification outlines the technical, security, and integration requirements for the deployment of the **Quest Enterprise Reporter** suite (Enterprise Application Registry Code: **ADQER**). This initiative is executed under the project charter **FND-59999**, specifically targeting items 6 and 7 of a critical, 9-part regulatory audit finding regarding Active Directory (AD) group nesting visibility and long-term lifecycle maintenance.

The primary objective of this architecture is to replace unsupportable, legacy in-house extraction scripts with a robust, vendor-supported Commercial Off-The-Shelf (COTS) solution. This new architecture isolates the heavy query loads of deep nested group evaluations from live production domain controllers, storing extracted configurations in an offline SQL database to allow safe, scalable access governance auditing [24, 63, 70, 74].

Based on the latest **Architecture Design Review** (reflecting decisions from the late August alignment session), the application has been assigned an inherent Threat and Risk Assessment (TARA) tolerance rating of **"insignificant"** [106, 149]. The system is being prepared for formal peer review (scheduled for next Thursday at 10:30 AM), with technical diagrams simplified to remove redundant optional DR compute nodes to save bank capital and streamline the implementation footprint [148, 149].

---

## 2. Business Requirements (BR)

### BR-01: Regulatory Audit Compliance (FND-59999)
*   **Requirement:** The solution must provide clear, automated, and sustainable visibility into complex, multi-level Active Directory nested group memberships [24, 61, 70].
*   **Compliance Deadline:** Sustainable, production-grade evidence of AD nested group hygiene must be compiled and submitted to internal/external auditors by **July 2027** [61, 66, 70].
*   **Success Criteria:** Provide consistent historical reporting that proves ongoing visibility, updated status, operational sustainability, and automated lifecycle maintenance of nested groups [24, 61, 67, 70].

### BR-02: Elimination of Technical Debt
*   **Requirement:** Decommission all legacy, home-grown PowerShell/LDAP extraction scripts [61, 65, 70].
*   **Rationale:** Existing options to generate AD nesting data involved highly customized code that was extremely difficult to adjust on demand. In-house testing demonstrated that these legacy scripts were not performant or sustainable over the long term [73]. This creates an immediate need for a robust, purpose-built COTS solution of ADQER's scope to guarantee reporting reliability [75].

### BR-03: Democratic Access to Governance Data
*   **Requirement:** Enable safe, self-service consumption of permission and membership data for partner business units without giving them direct administrative rights to Active Directory or database zones [63, 67].
*   **Presentation Standard:** The reporting output must be easily readable and simple to present for both technical and business audiences [100].
*   **Primary Consumers:** 
    *   **Asset Management Hub (AMH):** For software and hardware licensing compliance [64, 67].
    *   **Employee Enablement:** For user provisioning and group membership drift audits [64, 67].

### BR-04: Protection of Production Infrastructure Performance
*   **Requirement:** Eliminate direct, real-time querying of Active Directory Domain Controllers for complex group calculations during core business hours [61, 63, 94].
*   **Rationale:** Running raw, deep-nested LDAP queries against live production Domain Controllers during the proof-of-concept (POC) resulted in massive **12 to 15-hour execution runs**, risking directory throttling and authentication latency for standard business transactions [64, 73, 94].

---

## 3. Functional Requirements (FR)

### FR-01: Automated Directory Discovery Scheduling
*   **Requirement:** The system must execute automated discovery tasks to scan targeted Active Directory forests and domains [21, 25, 94].
*   **Frequency:** Configurable on a periodic basis (e.g., daily, weekly, or monthly) scheduled during designated off-peak maintenance windows [94].
*   **Target Scope:** The on-premises **TD Global Forest**, specifically including the following active directory domains [76, 78]:
    *   `TDBFG` (Primary global forest domain) [64, 76]
    *   `TDSecurities` [64, 76]
    *   `RNET` [78]
    *   `BKNG` [76, 78]
    *   `MelocheMonnex` (MMI) [64, 76, 78]
*   **SIT Validation Scope:** The system must connect with the designated domains in the **SIT (System Integration Testing)** environment to pull all group and membership data for validation prior to production deployment.

### FR-02: Relational Data Extraction Boundaries (Data Minimization)
*   **Requirement:** The discovery process must only extract relational group and group-membership configurations [65, 70, 93].
*   **Constraint:** The discovery process must **strictly exclude** highly sensitive credentials, password hashes, user credentials, or ACF2 IDs [65, 70, 93]. This limits the data classification of the offline SQL repository to **"Confidential"** rather than "Restricted" [65, 70, 93].

### FR-03: On-Demand and Scheduled Reporting Engine
*   **Requirement:** Authorized administrators must be able to design, save, and execute reports on on-premises AD objects, permissions, Organizational Units (OUs), Group Policy Objects (GPOs), and domain trusts [100, 144].
*   **Scope Adjustment:** Administrators must be able to adjust the scope and depth of reports as required to satisfy various audit use cases.
*   **On-Demand Capabilities:** Provide the capability to generate reports on-demand for nested AD security groups for real-time analysis and reporting.
*   **Reporting Specifics:**
    *   **Cyclical Nesting:** Report on cyclical group nesting structures (circular references and loops) for each domain.
    *   **Path & Depth:** Report on complete group nesting structures, including the explicit **Membership Path** and **Depth** metrics.
*   **Interface:** Users must access this engine via the **Report Manager thick client GUI** installed on administrative workstations [7, 63, 100].

### FR-04: Flat-File Export and Staging
*   **Requirement:** The Report Manager must support formatting and exporting query results into structured flat-file formats [100, 140].
*   **Supported Formats:** **CSV, HTML, and PDF** [100, 140].
*   **Delivery Route:** Automatically dump generated files to secure, designated file-staging directories on the local server or network share [34].
*   **Downstream Access:** Ensure exported reporting data is structured cleanly to be highly accessible for automated ingestion into other corporate platforms [30, 64].

### FR-05: Administrative Permission Actionability
*   **Requirement:** The reporting system must integrate with **Security Explorer** to bridge the gap between audit visibility and active remediation [97, 100].
*   **Action:** Administrators must have the capability to modify or revoke NTFS, share, and Active Directory object permissions directly from the reporting interface, avoiding the need to pivot across multiple management consoles [100].

---

## 4. Integration Requirements (IR)

### IR-01: TIBCO Identity Integration Broker
*   **Requirement:** Integrate the centralized ADQER database with the standard enterprise **TIBCO integration middleware** [48, 171].
*   **Workflow:**
    1.  TIBCO queries the offline SQL database to detect group delta changes [48, 172, 176].
    2.  TIBCO transforms relational database group tables into standardized **SCIM or JSON API payloads** [30, 48, 172].
    3.  TIBCO securely forwards the event-driven payloads to the destination cloud-native identity provider [48, 172].
*   **Throttling:** TIBCO must queue and throttle the delivery stream to respect the API rate limits of the cloud platform, preventing dropped packets or service lockouts during large weekend directory runs [48, 172].

### IR-02: Cloud IAM on Demand Access Enforcement
*   **Requirement:** Feed TIBCO's normalized API payloads into the **Cloud IAM on Demand** platform (e.g., Entra ID, Okta, or Ping Identity) [47, 49, 173].
*   **Objective:** Translate legacy on-premises AD nested groups into modern, cloud-native Role-Based Access Control (RBAC) policies to automate SaaS application provisioning and deprovisioning workflows [49, 172, 174].

### IR-03: Power BI Analytics Dashboard Ingestion
*   **Requirement:** Provide automated ingestion routes to transfer exported scheduled CSV reports into **Power BI** [64, 100].
*   **Objective:** Power BI will render interactive graphical dashboards (illustrating group membership counts, nested hierarchy depth, and operating system distributions) for consumption by AMH and Employee Enablement teams [100, 101, 102].
*   **Security Control:** By using file-based ingestion (CSV to Power BI), business partners consume rich analytics without requiring direct database access, isolating the secure SQL database zone [64, 95].

### IR-04: Splunk SIEM Operational & Audit Monitoring

#### IR-04.1: Data Ingestion & Log Sources
*   **Application Logs:** Local Splunk Universal Forwarders must actively monitor the core installation directories and log directories on both the primary ER Server and all individual ER Nodes [45]. This includes tracking file outputs from application log viewers and flat-file logging systems [45].
*   **Windows Server Event Logs:** Splunk Universal Forwarders must ingest Windows Security, Application, and System event logs from all virtual machines running ADQER workloads [45]. Specific filtering rules must be established to monitor for host service restarts, critical crash events, and failed administrative authentication attempts [45].
*   **Database Transaction Auditing:** Enable database-level transaction and auditing logs on the centralized SQL Server instance hosting the ADQER repository [45]. Logs must be ingested into Splunk to establish a forensic audit trail of direct table modifications, data exports, or unauthorized queries executed against relational Active Directory group-mapping tables [45].

#### IR-04.2: Log Normalization and Common Information Model (CIM) Alignment
*   **JSON Fields Formatting:** All application and integration logs forwarded to Splunk must be formatted in structured JSON or key-value pairs (`field=value`) to allow the Splunk indexing tier to parse fields automatically without regular expression overhead [46].
*   **Splunk CIM Mapping:** To align with bank monitoring templates, logging data must map directly to standard Splunk Common Information Model (CIM) fields, specifically the *Change*, *Authentication*, and *Inventory* data models [46].
    *   `user` / `src_user`: Maps the identity of the engineer or service account running the AD discovery task [46].
    *   `signature` / `action`: Tracks the exact operational state of the nested group scan (e.g., `Discovery_Started`, `Discovery_Completed`, `Discovery_Failed`) [46].
    *   `target`: Documents the FQDN of the specific Active Directory target domain or forest being queried [46].

#### IR-04.3: Security Use Cases & Correlation Alerts
Splunk SIEM correlation engines must be configured to trigger high-priority alerts for the following events:
*   **Anomalous Group Membership Spikes:** Alert if any single discovery scan run detects an unprecedented variance or spike in nested group membership changes (e.g., a variance exceeding a 5% baseline or a predefined threshold of nesting additions/removals), signaling potential privilege escalation or a rogue script [47].
*   **Alternate Credential Abuse:** Generate immediate alerts if any dedicated ADQER Alternate Credentials or Node Service Accounts attempt to authenticate or query AD from unauthorized IP addresses outside of the white-listed collection node footprint [47].
*   **Unauthorized Scope Modifications:** Trigger alerts if changes are made to discovery scan scopes, schedule boundaries, or exclusion filters within the Configuration Manager console outside of approved change-management windows [47].
*   **Discovery Job Failures and Database Outages:** Alert the IAM operations team if a scheduled discovery run fails, times out, or loses connection to the SQL Server database, ensuring compliance visibility is maintained [47].

#### IR-04.4: Index Optimization, Volume Control & Filtering
Because unpacking and querying thousands of nested AD relationships generates millions of relational metadata points, strict volume control mechanisms must be implemented at the source to prevent Splunk license exhaustion:
*   **Operational Telemetry Scope:** Restrict Splunk ingestion strictly to high-value operational telemetry, job metadata (such as scan duration, total object counts, and success/failure states), security event logs, and error logs [48]. The system is strictly prohibited from dumping raw, extracted Active Directory database records or membership list rows directly into Splunk indexes [48].
*   **At-Source Log Filtering:** Configure Splunk Universal Forwarder outputs to drop repetitive, low-value informational events—such as routine connection keep-alives or heartbeat pings between nodes and the central manager server—before they are sent over the network [48].
*   **Dedicated Restricted Index:** Route all ingested security and operational logging data to a dedicated, access-restricted index (`idx_iam_discovery`) [48]. Set a strict hot/warm retention period aligned with bank audit standards (e.g., 90 days of hot/warm storage, with long-term retention offloaded to cold archiving) [48].

### IR-05: CyberArk Privileged Access Management (PAM)
*   **Requirement:** All background ADQER server service accounts and domain scan accounts must be registered, rotated, and checked out dynamically using the standard enterprise **CyberArk** platform [7, 62, 120].
*   **Credential Protocol:** Interactive administrator logins to the servers hosting the ADQER applications must be brokered and logged exclusively via CyberArk jump servers [7, 62, 120].

---


## 5. Network Topology, Logical Flows & Port Mapping Requirements

### 5.1. Decoupled Multi-Tier Component Topology
The ADQER architecture implements a decoupled, multi-tier design that segregates administrative control, polling orchestration, parallel collection, offline storage, and safe data consumption. The core component layout comprises:
*   **Configuration Manager:** The administrative thick-client console used by engineers to define target discovery scopes, schedules, and cluster credentials.
*   **ER Server (Enterprise Reporter Server):** Placed in the standard App Zone to act as the central management coordinator and workload scheduler.
*   **ER Node(s):** Scalable, distributed worker virtual machines (stacked in a parallel processing cluster) deployed in proximity to target domains.
*   **SQL Server:** The centralized relational database server hosting the offline directory snapshot repository.
*   **Report Manager:** The thick-client reporting GUI used to run queries, analyze nested group structures, and export deliverables.

### 5.2. Operational Communication Flows
To prevent performance degradation on both WAN networks and Active Directory infrastructure, communication is divided into three distinct operational flows:
1.  **Scope Configuration & Orchestration (Control Plane):** Administrators configure discovery parameters within the Configuration Manager. The primary ER Server then distributes scheduled collection tasks to the clustered ER Nodes across port **TCP 7738**.
2.  **Parallel Target Enumeration (Polling Plane):** Clustered ER Nodes query localized Active Directory Domain Controllers and File Servers using agentless, target-specific protocols (e.g., LDAPS across port **TCP 636** or SMB across **TCP 445**). Scans operate under least-privilege service accounts to extract nested group metadata.
3.  **Direct Ingestion & Isolation (Data Plane):** To prevent bottlenecking at the primary manager, each ER Node streams bulk extraction packages directly to the central SQL Server instance over port **TCP 1433**. The Report Manager client queries this SQL database directly over **TCP 1433** to run reports, completely isolating heavy nested group lookup queries from live production Domain Controllers.

### 5.3. Logical Network Port & Protocol Bindings
To enforce perimeter defenses, network firewalls must be configured to permit only the following explicit traffic flows and port bindings:

| Source | Destination | Protocol / Port | Purpose | Security / Access Context |
| :--- | :--- | :--- | :--- | :--- |
| **Admin Workstation** | **Primary ER Server** | **RDP (TCP 3389)** | Remote system administration, scan configuration, and report generation via thick GUI. | Session-logged, restricted jump server / checkout access. |
| **Configuration Manager** | **AD DCs & File Servers** | **AD/File Specific** | Verifying domain connectivity, schema parameters, or target reachability during scope setup. | Bound to logged-in user credentials. |
| **Report Manager** | **Primary ER Server** | **TCP 7738** | Control-plane requests, communication with the central service, and operational reporting status. | Internal control-plane traffic. |
| **Report Manager** | **SQL Server DB** | **TCP 1433** | Direct read queries against relational tables to generate reports, trees, and exports. | Decoupled reporting path; isolates live DCs. |
| **Primary ER Server** | **SQL Server DB** | **TCP 1433** | Writing system configurations, recording job execution status, and reading metadata. | Core application metadata storage. |
| **Primary ER Server** | **Clustered ER Nodes** | **TCP 7738** | Bidirectional internal control communication, assigning jobs, and receiving heartbeats. | Clustered control-plane orchestration. |
| **Clustered ER Nodes** | **SQL Server DB** | **TCP 1433** | Committing bulk extracted Active Directory and file server data to database tables. | High-speed direct ingestion path. |
| **Clustered ER Nodes** | **AD Domain Controllers** | **LDAPS (TCP 636)** | Secure, encrypted directory querying of nested group objects across domains. | Read-only Alternate Credentials; no write permissions. |
| **Clustered ER Nodes** | **AD Domain Controllers** | **LDAP (TCP/UDP 389)** | Standard Active Directory directory querying and multi-domain lookup. | Standard AD query channel. |
| **Clustered ER Nodes** | **AD Domain Controllers** | **Global Catalog (TCP 3268 / SSL 3269)** | Querying multi-domain group memberships and universal groups across enterprise trusts. | Forest-wide cross-trust traversal. |
| **Clustered ER Nodes** | **AD Domain Controllers** | **Kerberos (TCP/UDP 88)** | Authentication of node service accounts across forest and domain boundaries. | Cryptographic verification path. |
| **Clustered ER Nodes** | **AD Domain Controllers** | **DNS (TCP/UDP 53)** | Cross-domain name resolution and target domain controller localization. | Infrastructure discovery services. |
| **Clustered ER Nodes** | **Windows File Servers** | **SMB (TCP 445)** | Scanning shared folder structures, NTFS permissions, and NTFS security attributes. | Remote file storage inspection. |
| **Clustered ER Nodes** | **AD DCs & File Servers** | **NetBIOS (UDP 137 / TCP 139)** | Supporting remote target inspection and legacy management connectivity. | Heuristic target access channel. |
| **TIBCO Broker** | **SQL Server DB** | **TCP 1433** | Querying relational tables to extract scheduled or event-driven group membership deltas. | Read-only delta extraction path. |
| **TIBCO Broker** | **Cloud IAM on Demand** | **HTTPS (TCP 443)** | Forwarding normalized SCIM/JSON identity payloads to Entra ID/Okta. | Encrypted REST API with traffic throttling. |

### 5.4. Credential Segregation & Isolation Model
To maintain a strict least-privilege posture and protect Active Directory as a bank Digital Crown Jewel, the application segregates privileges across three distinct credential spheres:
*   **Logged-In User Credentials (Solid Line):** Governs human-to-system interactions, administrative scope setups, and GUI console management. Access is controlled via Active Directory RBAC groups.
*   **Server Service Credentials (Dotted Line):** Controls internal control-plane traffic between the primary ER server, worker nodes, and the database. This service account is vaulted in CyberArk and holds zero direct read permissions on target Domain Controllers.
*   **Node / Alternate Credentials (Dashed Line):** Isolates data-plane target enumeration from management communications. These domain service accounts hold strictly Read-Only rights to query AD objects, ensuring target read permissions remain strictly partitioned from database write permissions.


### 5.5. Network Zoning and Location Matrix
To assist the network security and firewall engineering teams, the physical and logical boundaries of the ADQER deployment across the Barrie Data Centre (BDC) and the broader TD Enterprise Network are mapped below:

| System Component | Host Operating System / Tech | Logical Network Zone | Physical Hosting Location | Access Controls & Hardening | Role in Architecture |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Primary Discovery Manager (ER Server)** | Windows Server 2022 | VMC2 App Zone [6, 106, 126] | Barrie Data Centre (BDC) Private Cloud [6, 64] | CyberArk PAM [7, 120], AAL2 Admin GUI [7, 114], RDP brokered via jump server [7, 62]. | Central orchestration, job scheduling, and control-plane dispatch. |
| **Distributed Collection Nodes (ER Nodes)** | Windows Server VM Cluster | VMC2 App Zone [6, 106, 126] | Barrie Data Centre (BDC) Private Cloud [6, 64] | Strictly read-only service accounts (Alternate Credentials) [19, 22], EDR whitelisting [31, 32]. | Parallel directory polling, LDAP/SMB scanning, and direct SQL database ingestion. |
| **Central ADQER Database** | SQL Server 2022 Instance | VMC2 Data Zone [6, 106, 126] | Barrie Data Centre (BDC) Private Cloud [6, 64] | SQL Transparent Data Encryption (TDE) [114, 120], TCP 1433 restriction, restricted db roles [45]. | Centralized storage of offline relational group/membership snapshots (Confidential data only, no credentials) [65, 70, 93]. |
| **Target Active Directory DCs** | Active Directory Services | Core Services Zone [6, 107, 126] | TD Enterprise Network (On-Premises) [64, 76] | Multi-domain trusts [76, 78], read-only domain query rights, credential segregation [22]. | Target authentication forest (`TDBFG`, `TDSecurities`, `RNET`, `BKNG`, `MMI`) [64, 76, 78]. Designated Digital Crown Jewel. |
| **Target Windows File Servers** | NTFS Shared Storage | Standard Server Zone | TD Enterprise Network (On-Premises) | SMB TCP 445 restriction [34], read-only inspection alternate credentials [19]. | Target directories for NTFS permissions and security group audits. |
| **Admin Workstations (Report/Config GUI)** | Windows 10/11 Desktop Client | Client Access Zone | TD Corporate Network / VPN | AD Group-Based RBAC [7, 120], AAL2 MFA Checkpoint [7], Windows Hello for Business [7, 122]. | Thick-client user interfaces for administrative configuration and reporting [7, 63, 100]. |
| **CyberArk Jump Server** | Hardened Bastion Host | Management Access Zone [7, 62] | TD Secure Management Tier | Brokered and session-logged RDP connections, Multi-Factor Authentication. | Bastion gateway for server admin logins and automated service account credential rotation [7, 62, 120]. |
| **TIBCO Integration Broker** | TIBCO Middleware Cluster | Standard App Zone [48, 171] | TD Enterprise Network | Read-only SQL access, encrypted REST APIs, throttled SCIM outbound connections [48, 172]. | Identity integration broker that queries SQL deltas and pushes throttled SCIM payloads to the cloud [48, 171]. |
| **Cloud IAM on Demand** | Okta / Entra ID | External SaaS/Cloud Zone | Multi-Tenant Cloud Platform [47, 49] | API Rate Limiting, HTTPS TCP 443, OAuth/SAML token validation [48, 172]. | Downstream automated cloud identity provisioning and access policy enforcement [49, 172]. |

### 5.6. Forest-Specific Node Deployment Models (Clustered vs. Standalone)
To maintain a cost-effective infrastructure footprint and prevent performance bottlenecks across enterprise trusts, the deployment model scales depending on the forest complexity:
*   **Clustered Multi-Node Deployment (TD Global Forest):** For multi-domain forests (e.g., `TDBFG`, `TDSecurities`, and `RNET`), the architecture mandates the deployment of a central **Enterprise Reporter Server** coordinating with a load-sharing cluster of distributed **ER Nodes** [21, 27, 94]. This ensures directory-heavy nesting calculations are performed locally, preventing the 12-to-15-hour bottlenecks observed in legacy processes [64, 73, 94].
*   **Standalone Instance Deployment (BKNG & MMI Forests):** For single-domain standalone forests like **BKNG** and **MMI** (MelocheMonnex), the system is deployed as a simplified, self-contained, and non-clustered footprint. Because these environments consist of a single domain, they do not suffer from multi-domain cross-trust latency. This allows them to run discovery tasks directly from standalone instances without requiring additional distributed collection node VMs, optimizing hardware utilization and saving bank capital [8, 88].

---

## 6. Non-Functional Requirements (NFR)

### Security (SEC)
*   **NFR-SEC-01: Server Session Authentication Assurance Level 1 (AAL1):** 
    *   *Specification:* Administrative connection directly onto the Windows Server host environments over Remote Desktop Protocol (RDP) relies on Windows domain authentication without native MFA integration (classified as **AAL1**) [149].
    *   *Mitigation & Peer Review:* Because this standalone application sits in a "gray zone" of enterprise MFA mandates, Security Architect **Marshall Yan** must formally review the security architecture section of the AD document. This step is a mandatory prerequisite to clear compliance concerns prior to the upcoming peer review session [148, 149].
*   **NFR-SEC-02: Strategic Network Isolation:** 
    *   The ADQER application servers (Primary Discovery Manager and Collection Nodes) must sit securely within the standard enterprise **App Zone** [6, 106, 126, 273].
    *   The centralized backend database must sit securely within the dedicated **Database Zone** [6, 106, 126, 273].
    *   Application components are strictly prohibited from residing in the highly restricted **Core Services Zone** where the live AD Domain Controllers are hosted [6, 107, 126, 273].
*   **NFR-SEC-03: Data Encryption (TDE & In-Flight):** 
    *   *At-Rest:* The backend SQL Server instance must be configured with Transparent Data Encryption (TDE) to secure database files on disk [114, 120, 149].
    *   *In-Flight:* All network communications between localized collection nodes, the central Discovery Manager, and the database server must enforce SSL/TLS encryption [19, 26, 149].
*   **NFR-SEC-04: Endpoint Detection & Response (EDR) Whitelisting:** Because the automated, deep-nested Active Directory scanning queries closely resemble the network reconnaissance behaviors of a threat actor, localized collection node executables, their designated Alternate Credentials, and high-volume LDAP/RPC/WMI querying patterns must have behavioral and heuristic exclusion rules applied in the corporate EDR/Antivirus systems [31, 32]. This prevents active blocks or false-positive Security Operations Center (SOC) alerts [32, 55].

### Availability & Disaster Recovery (AV / DR)
*   **NFR-AV-01: Cost-Effective Non-Clustered DB Model:** 
    *   *Specification:* Due to the application's "insignificant" tolerance rating, the production environment relies on a **single, standalone SQL Server 2022 database instance** [8, 149].
    *   *Exclusion:* The architecture **explicitly excludes** expensive active-active SQL clustering, Always On Availability Groups, or dedicated disaster recovery reporting nodes, saving considerable capital and operational maintenance complexity [8, 107, 113, 149, 274].
*   **NFR-AV-02: VMware Hypervisor Auto-Reboot:** In the event of a physical server hardware failure, the system relies on the VMware hypervisor to automatically reboot and spin the virtual machines back up on surviving physical hardware nodes in the local virtual cluster [8, 107, 113, 275].
*   **NFR-AV-03: SQL Database Portability and Encryption Key Recovery:**
    *   During the initial installation, a unique database encryption key must be generated and immediately saved in the enterprise secure password vault [8, 64, 88].
    *   In a catastrophic server failure, database portability allows a newly deployed instance of the ADQER Manager to instantly link back and read the surviving SQL Server database by applying this vaulted encryption key [8, 64, 88].
*   **NFR-AV-04: Active-Passive DR Replication:** Replicate the core application servers to a secondary disaster recovery site (utilizing VMware Site Recovery Manager) [45].
*   **NFR-AV-05: Redundant Site Load Distribution:** Distribute remote scanning nodes across Site A (Primary) and Site B (Secondary). If Site A goes down, scanning tasks must automatically route and execute through surviving nodes in Site B [44].
*   **NFR-AV-06: Infrastructure Scaling Footprint:** The disaster recovery architecture must allocate a total scaling capacity of up to **18 servers** (averaging approximately **6 servers per environment** across lower, production, and DR tiers) to allow risk-based resource scaling across domains during failovers [8, 88, 89].

### Performance & Scalability (PER)
*   **NFR-PER-01: Off-Peak Scan Isolation:** Active Directory discovery tasks must be strictly scheduled during off-peak operational hours to guarantee that production directory lookup latency remains entirely unaffected [94].
*   **NFR-PER-02: Distributed Query Clustering (Node-Manager Splitting):** To prevent network performance degradation over WAN links, the system must utilize remote, localized collection nodes deployed in proximity to target domains (using VMC2 nodes). The primary manager coordinates execution, but localized nodes run queries within local domains and aggregate results before transmitting compressed relational tables back to the central database [21, 27, 94, 149].
*   **NFR-PER-03: Vendor Compute Sizing Guidelines (PAT & PROD):**
    *   *Specification:* While the DEV self-service portal limits server provisioning to 8 GB RAM, the PAT (Pre-production Audit Testing) and PROD environments must align directly with official vendor sizing guidelines [149].
    *   *Minimum Sizing:* Both PAT and PROD servers must be provisioned with a **minimum of 16 GB of RAM** and adequate CPU cores to handle active nested group calculations and multi-threading [17, 149].

---

## 7. Proof of Concept (POC) Findings & Performance Optimizations

### 6.1. POC Environment Limitations
During initial validation, the engineering team executed a Proof of Concept (POC) to verify the feasibility of scanning the enterprise directory [61, 179].
*   **Reduced Scope Infrastructure:** The POC was executed on a highly condensed sandbox footprint consisting of only **one (1) server**, compared to the distributed multi-node architecture recommended for full deployment [64, 94].
*   **Scale Challenges:** Running scans across this reduced-scope hardware immediately revealed substantial data processing limitations when processing the domain's extensive dataset.

### 6.2. Technical Bottlenecks
Three primary performance bottlenecks were identified during the single-server scans [64, 94]:
*   **Deep Group Nesting Complexity:** Branching membership paths and deeply nested group structures generated exponentially large, highly relational data workloads that strained standard memory.
*   **Out-of-the-Box (OOB) Query Failures:** Executing standard out-of-the-box reporting queries resulted in excessive runtimes and complete process failures.
*   **Timeout Limitations:** The queries failed to complete even when application and database transaction timeout values were raised to their absolute maximum limits.

### 6.3. Engineering Optimizations and Resolutions
To unblock the implementation, the engineering team collaborated closely with Quest support to develop custom optimization protocols:
*   **SQL Temp Table Optimization:** Quest database engineers implemented highly optimized queries utilizing temporary tables within the backend database, dramatically reducing memory overhead and disk I/O.
*   **Shortest Path Redesign:** Out-of-the-box reports were rewritten and redesigned to search for and return only the **shortest membership path** results, optimizing relational calculation paths.
*   **Scalability Proof:** The optimized database modifications successfully generated the required report structure and contents. This proved that with appropriate query optimization, the ADQER solution scales effectively across large datasets and satisfies all core regulatory audit parameters.
*   **Vendor Support Quality:** The POC demonstrated high-quality, responsive vendor collaboration. Quest provided strong support throughout the engagement, actively delivering custom queries, participating in active troubleshooting, and partnering closely to resolve blocking issues [179].

---

## 8. Governance, Vetting & Lifecycle Onboarding Requirements (NTA, NTI, CGA, TARA)

### 7.1. New Technology Assessment (NTA) & Procurement Vetting
*   **Strategic Purpose:** Outlines the architectural validation and business case approval of newly introduced commercial software at the bank. Because the implementation introduces new tools to the environment, it must undergo NTA vetting [178, 179].
*   **Dual-Tool Scope:** Individual NTA records must be concurrently drafted, reviewed, and finalized for both:
    1.  **Quest Enterprise Reporter** (the primary discovery tool) [178, 179].
    2.  **Quest GPO Admin** (the bundled Group Policy management tool, acting as the mandatory corporate replacement for the deprecated Microsoft AGPM utility) [178, 179].
*   **Operational Inputs:** The successful proof-of-concept (POC) performance metrics, query optimizations (temp tables), and documented test cases must be directly embedded into the NTA submission package to substantiate viability to the technology owner [178, 179].
*   **Sequence Dependency:** Architectural NTA approval of the business case represents a strict prerequisite and **must be fully finalized and signed off before** initiating the security-focused NTI phase [66, 179, 181].

### 7.2. New Technology Introduction (NTI) & Environment Certification
*   **Strategic Purpose:** The NTI workflow represents the formal certification process proving that a pre-approved technology conforms to the bank's strict infrastructure build, secure configuration, and operational support standards [66, 179].
*   **ServiceNow Compliance Integration:** To track progress and achieve environmental certification, a dedicated technology record and an **active L1 ID** must be formally registered and maintained in ServiceNow [62, 63, 66]. The NTI process cannot be advanced or completed without this active ServiceNow linkage [66, 149].

### 7.3. Threat and Risk Assessment (TARA) & Security Sign-Off
*   **Strategic Purpose:** A comprehensive security risk assessment conducted in direct partnership with the Business Information Security Officer (BISO) to evaluate compliance with bank safety rules [110, 114, 122].
*   **Risk Profile & Sizing Strategy:** ADQER has been formally assigned an inherent TARA tolerance rating of **"insignificant"** [148, 149]. This rating legally justifies the cost-saving, simplified infrastructure design (standalone SQL Server, standard App Zone routing, and VMware hypervisor-level auto-reboots) [107, 113, 149, 166].
*   **Directory Crown Jewel Containment:** Despite the "insignificant" business-criticality rating, because the tool queries the Active Directory production forest (designated as a bank Digital Crown Jewel), the TARA security sign-off is conditionally dependent on enforcing strict identity containment:
    1.  Maintaining read-only permissions on Alternate Credentials [22, 26].
    2.  Checking out background scan accounts exclusively via CyberArk PAM [7, 62, 120].
    3.  Validating AAL2 multi-factor session security for administrator workstation thick clients [7, 114, 120, 122].

### 7.4. Cyber Governance Assessment (CGA) Control Alignment
*   **Strategic Purpose:** Enforces alignment between infrastructure onboarding controls and corporate cyber security policies.
*   **Concurrent Approvals:** The CGA must be completed and signed off concurrently with the AD (Architecture Design) and NTA reviews to synchronize overlapping risk deliverables and prevent implementation logjams [178, 179].

### 7.5. Architecture Review Board (ARB) Formal Presentation
*   **Strategic Purpose:** Because the Quest implementation introduces new, enterprise-wide directory discovery capabilities, the AD and NTA packages cannot be signed off offline and require a formal board defense [179].
*   **Presentation Workflow:** The primary engineer (Jason) and architectural coach must formally present the AD and NTA packages during a scheduled ARB session (Tuesday at 1:00 PM) [178, 179]. Securing the ARB's formal approval is the gating dependency to generate the design certificates required to unblock PAT and PROD server provisioning [179].

---

## 9. Non-Functional Requirements Governance (IST DRAM Tool)

### 8.1. DRAM Publishing Requirement
*   **Requirement:** To prevent project blockages, all Non-Functional Requirements (NFRs) must be formally published and cataloged in the enterprise **IST (DRAM) tool** [148, 149].
*   **Execution Steps:** A designated technology assessment delegate (Laney or Jason) must log into the IST tool to manually generate a "core function" record, pull the basic TIDAR meta-record, and complete the detailed NFR checklist [148, 149].
*   **Downstream Impact:** Finalizing this metadata in the IST tool is a critical gating dependency to unblock the compilation of the **Project Initiation Document (PID)** and advance the project through the **Design Unit Review (DUR)** and **Architecture Review Board (ARB)** approval gates [148, 149, 198].

---

## 10. Glossary

*   **ADQER:** The official enterprise application registry code assigned to the Quest Enterprise Reporter suite [5, 61, 119].
*   **AAL1 (Authentication Assurance Level 1):** Workstation or server session authentication utilizing standard credentials (e.g., single-factor passwords or standard RDP) without mandatory MFA [149].
*   **AAL2 (Authentication Assurance Level 2):** A security standard requiring multi-factor authentication or cryptographic keys (such as hardware tokens or Windows Hello for Business) to prove user identity [7, 120].
*   **Alternate Credentials:** Managed domain-user accounts with read-only AD rights checked out via CyberArk to perform automated directory scans without using interactive admin accounts [19, 22, 32].
*   **App Zone:** The standard enterprise internal network segment where business application servers are hosted, isolated from the core security layers [6, 64, 126, 273].
*   **AMH (Asset Management Hub):** A downstream enterprise business unit that consumes permissions and group data to audit and verify software licensing compliance [64, 67].
*   **ARB / Architecture Review Board:** The senior peer review board that formally reviews and issues design certificates for new technology implementations [128, 179].
*   **BISO:** Business Information Security Officer [61, 110].
*   **CGA / Cyber Governance Assessment:** Formal control check-offs that align technological deployments with overlapping corporate compliance structures [178, 179].
*   **COTS (Commercial Off-The-Shelf):** Standard, vendor-supported software products purchased and integrated into the enterprise ecosystem, replacing custom in-house code [5, 66, 112].
*   **Core Services Zone:** A highly secured internal network segment reserved specifically for critical enterprise infrastructure directory assets, such as Active Directory Domain Controllers [6, 107, 126, 273].
*   **DCJ (Digital Crown Jewel):** Assets classified as critical to the survival and basic security of the enterprise. Active Directory is designated as a DCJ, mandating strict access controls [200].
*   **DRAM / IST:** Operational governance and Non-Functional Requirement checklist tools used to catalog compliance metrics and generate design certificates [148, 149].
*   **DUR / Design Unit Review:** The peer review panel where design leads present implementation plans for infrastructure unblocking [148].
*   **EDR (Endpoint Detection & Response):** Heuristic and behavior-based antivirus monitoring platforms that detect, flag, and block malicious system activity [31, 32].
*   **FND-59999:** The unique identifier of the critical regulatory audit finding driving the ADQER remediation project [1, 24, 61, 72].
*   **GPO (Group Policy Object):** A collection of active directory configuration settings that define what a system looks like and how it behaves for a defined group of users or computers [144].
*   **NTA / New Technology Assessment:** The architectural approval phase confirming the business validity of procuring and deploying a third-party commercial application [61, 66, 179].
*   **NTI / New Technology Introduction:** The environmental certification phase proving a pre-approved technology meets all standard network and system controls [66, 179].
*   **SCIM (System for Cross-domain Identity Management):** An open standard protocol that automates user and group identity exchanges across distinct identity domains and cloud applications [30, 48].
*   **TARA (Threat and Risk Assessment):** A formal security evaluation conducted in partnership with the BISO to identify, measure, and mitigate security threats to newly deployed systems [61, 110, 122].
*   **TIBCO:** The enterprise middleware integration broker used to query, translate, and securely throttle AD database deltas into API streams [48, 171].
