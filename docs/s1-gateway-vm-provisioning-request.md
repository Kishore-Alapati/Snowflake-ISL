# S1 Gateway – Creation of Three Azure Virtual Machines

## Status Update

Requirements for all three S1 Gateway virtual machines have been consolidated into a single specification covering VM names, Azure networking, subnet details, VM sizing, disk configuration, software installation and access permissions.

Acceptance criteria have also been updated to clearly define the expected deliverables.

**Open item:** The subnet for `WSXPRODS1GW03` needs confirmation before provisioning.

## 1. Objective

Request NEL ICT to provision three virtual machines for the S1 Gateway infrastructure under the LDS-Wessex-Production subscription.

All three VMs must be deployed within the specified virtual network, with each VM assigned to its respective subnet.

## 2. Azure Infrastructure Details

* Subscription: LDS-Wessex-Production
* Virtual Network: vnet-uks-lds-wessex-prod-01
* Number of VMs: 3

## 3. Virtual Machine Specifications

### VM 1

* VM Name: WSXPRODS1GW01
* Virtual Network: vnet-uks-lds-wessex-prod-01
* Subnet: lds-wessex-tpp-gateway-subnet
* Operating System: Windows 11
* VM SKU: Standard_D4ads_v5
* CPU: 4 cores
* Memory: 16 GB
* OS Disk: 1 TB
* Data Disk: 2 TB

### VM 2

* VM Name: WSXPRODS1GW02
* Virtual Network: vnet-uks-lds-wessex-prod-01
* Subnet: lds-wessex-tpp-gateway1-subnet
* Operating System: Windows 11
* VM SKU: Standard_D4ads_v5
* CPU: 4 cores
* Memory: 16 GB
* OS Disk: 1 TB
* Data Disk: 2 TB

### VM 3

* VM Name: WSXPRODS1GW03
* Virtual Network: vnet-uks-lds-wessex-prod-01
* Subnet: To be confirmed
* Operating System: Windows 11
* VM SKU: Standard_D4ads_v5
* CPU: 4 cores
* Memory: 16 GB
* OS Disk: 1 TB
* Data Disk: 2 TB

## 4. Software Requirements

Install the following software on all three VMs:

* Standard NEL ICT software.
* S1 Gateway software.

## 5. Access and Permissions

* Replicate the same permissions currently configured on the existing VM ISLPRODS1GW01.
* Obtain the list of users who require access.
* Grant the required permissions to the agreed users across all three VMs.

## 6. Additional Requirements

* Confirm VM SKU (`Standard_D4ads_v5`) and Azure capacity availability.
* Check reservation requirements with Geoff, DC and Bill.
* Ensure all VMs are provisioned in the LDS-Wessex-Production subscription.
* Ensure each VM is deployed in its designated subnet.
* Confirm the subnet for WSXPRODS1GW03 before provisioning that VM.

## 7. Expected Deliverables

* Three successfully provisioned S1 Gateway virtual machines.
* Required operating system and disk configurations.
* Standard ICT and S1 Gateway software installed.
* Required network configuration completed.
* Existing permissions replicated.
* Confirmation of successful provisioning and access testing.

## 8. Acceptance Criteria

The following criteria must be met before this task can be considered complete:

1. Three virtual machines must be provisioned with the agreed VM names:
    * WSXPRODS1GW01
    * WSXPRODS1GW02
    * WSXPRODS1GW03
2. All three VMs must be created in the LDS-Wessex-Production subscription.
3. Each VM must be deployed in its designated virtual network and subnet.
4. The agreed VM SKU (`Standard_D4ads_v5`), AMD processor, 4 vCPUs and 16 GB RAM must be configured.
5. Each VM must have a 1 TB OS disk and a 2 TB data disk.
6. The agreed Windows operating system (Windows 11) must be installed.
7. Standard NEL ICT software and S1 Gateway software must be installed.
8. Existing permissions and access configurations from ISLPRODS1GW01 must be replicated.
9. Access must be granted to the agreed list of users.
10. ICT must complete provisioning, validate connectivity and confirm successful handover to the requesting team.
