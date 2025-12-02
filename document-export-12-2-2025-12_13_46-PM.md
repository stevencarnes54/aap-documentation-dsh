# Ansible Automation Platform (AAP)

# Ansible Automation Platform 2.5 Deployment Documentation
## Table of Contents
1. [﻿Overview](https://#overview) 
2. [﻿Architecture Diagram](https://#architecture-diagram) 
3. [﻿Node Roles and Responsibilities](https://#node-roles-and-responsibilities) 
4. [﻿High-Availability Configuration](https://#high-availability-configuration) 
5. [﻿Storage Setup](https://#storage-setup) 
6. [﻿Ansible Job Task Request Routing](https://#ansible-job-task-request-routing) 
7. [﻿Critical Configuration Examples](https://#critical-configuration-examples) 
8. [﻿Maintenance and Upgrade Guidelines](https://#maintenance-and-upgrade-guidelines) 
9. [﻿References](https://#references) 
---

## Overview
_Provide a brief summary of the deployment, its purpose, and the environment in which it is implemented._

---

## Architecture Diagram
![Figure 1](./figure-1-export-12-2-2025-12_13_46-PM.svg)

![Figure 2](./figure-2-export-12-2-2025-12_13_46-PM.svg)

---

## Node Roles and Responsibilities
| Node Type | Quantity | Role Description |
| ----- | ----- | ----- |
| Controller | 2 | _Describe responsibilities here_ |
| Hub | 2 | _Describe responsibilities here_ |
| Execution | 2 | _Describe responsibilities here_ |
| Hop | 1 | _Describe responsibilities here_ |
| PostgreSQL | 2 | _Describe responsibilities here_ |
| Gateway | 2 | _Describe responsibilities here_ |
| Ceph Storage | 3 | _Describe responsibilities here_ |
---

## High-Availability Configuration
### PostgreSQL Cluster
- **HA Mechanism:** RedHat Pacemaker with VIP failover 
- **VIP Address:** _Document the VIP used_ 
- **Failover Procedure:**
_Describe how failover occurs and how Pacemaker manages the cluster_
### Gateway Nodes
- **HA Mechanism:** RedHat Pacemaker with VIP failover 
- **VIP Address:** _Document the VIP used_ 
- **Failover Procedure:**
_Describe how failover occurs and how Pacemaker manages the gateways_
---

## Storage Setup
- **Ceph Storage Cluster:** 3 nodes
- **NFS Share:** _Describe NFS export configuration and mounting on Hub nodes_
- **Mount Points:** _List relevant mount points on Hub nodes_
- **Redundancy and Performance Considerations:**
_Summarize any tuning or redundancy features in place_
---

## Ansible Job Task Request Routing
1. **Step 1:** _Describe initial entry point (e.g., user submits job to Controller Node)_
2. **Step 2:** _Detail how the request is processed and routed through the system_
3. **Step 3:** _Explain how Hub Nodes interact with storage and Execution Nodes_
4. **Step 4:** _Summarize job execution and result collection_
5. **Step 5:** _Describe any relevant network or gateway routing_
6. **Step 6:** _Mention how the response is delivered back to the user_
---

## Critical Configuration Examples
### Example: Pacemaker Resource for PostgreSQL VIP
```shell
# Example command or snippet here
```
### Example: NFS Mount Configuration on Hub Node
```shell
# Example configuration here
```
_Include other relevant configuration snippets for critical components._

---

## Maintenance and Upgrade Guidelines
- **Routine Maintenance:**
_List routine checks, backups, and monitoring tasks_
- **Upgrade Procedures:**
_Outline high-level steps for upgrading components with minimal downtime_
---

## References
- _Link to official documentation, internal wikis, or other resources as applicable_


