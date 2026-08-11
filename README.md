# ENTERPRISE-SIEM-INFRASTRUCTURE-DEPLOYMENT-ONBOARDING
Engineered an isolated, cross-platform SIEM testing cluster; deployed client endpoint tracking engines across remote instances and configured custom XML schemas to capture host telemetry.
## Section Overview
This module documents the step-by-step engineering deployment of the **Wazuh SIEM/EDR centralized architecture**. It highlights system optimization, network alignment over NAT pipelines, secure host onboarding, and platform-native configuration hardening.
##  1. Infrastructure Architecture Specification
To simulate a real corporate operations environment, the testing cluster was built using a distributed client-server model inside an isolated virtualization network layer:

*   **SIEM Manager Node (Central Engine):** Hosted on a Linux operating system, executing the core log decoders, automated ruleset engines, and the backend OpenSearch indexing cluster.
*   **EDR Endpoint Node (Target Client):** Hosted on a remote Windows 11 host operating system running the local Wazuh service engine.
*   **Network Transport Layer:** Interconnected over a dedicated host-only **NAT network pipeline**, routing secure, encrypted tracking logs natively across the network on port **`1514 (TCP)`**.

---
##  2. The Engineering Deployment Workflow

### Phase A: Optimizing the SIEM Cluster Footprint
During the initialization of the backend Java-based database layer (OpenSearch Indexer), the service encountered localized engine stalls due to system memory allocation boundaries. 
*   **Triage Action:** Analyzed the system crash dumps via `unix_chkpwd` and cluster logs. Bypassed the failure by manually modifying the Java Virtual Machine profile template file:
    ```bash
    sudo nano /etc/wazuh-indexer/jvm.options
    ```
*   **Remediation:** Manually tuned the memory flags (`-Xms` and `-Xmx`) to scale dynamically to 50% of total host RAM capacity, stabilizing the central logging architecture.
### Phase B: Automated Windows Agent Onboarding
Bypassed manual localized execution models by leveraging centralized script generation to deploy telemetry agents to the remote client:
1.  Generated an encrypted deployment string mapping the destination token back to the Linux manager IP.
2.  Executed the installation payload via an elevated administrative **Windows PowerShell** command pipe line.
3.  Initialized the background tracking hook securely using platform-native service directives:
    ```powershell
    NET START WazuhSvc
    ```

---
##  3. System Hardening & Telemetry Optimization
To ensure the SIEM captured enterprise-grade threat indicators without triggering resource exhaustion or alert fatigue, the Windows client configuration file (`ossec.conf`) was optimized.

### Implementation:
Added targeted XML log collection channels (`<localfile>`) to parse native Event Viewer pipelines (`Application`, `Security`, `System`) alongside custom File Integrity Monitoring (FIM) rulesets:

---

##  4. Operational Status Verification (Proof of Concept)
Following runtime adjustments, the central Linux manager successfully validated communication with Agent `005` (`node01`). The deployment state verified as **Active**, and the system inventory daemon successfully extracted deep host metrics, networking interface profiles, and local User Security Identifiers (SIDs).
