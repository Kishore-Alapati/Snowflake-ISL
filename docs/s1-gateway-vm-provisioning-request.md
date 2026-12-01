# S1 Gateway – Request to Provision Three Azure Virtual Machines

## 1. Objective

Request NEL ICT to provision **three** virtual machines for the S1 Gateway infrastructure under the **LDS-Wessex-Production** subscription.

All three VMs must be deployed in the specified virtual network, with each VM placed in its designated subnet.

## 2. Azure Environment

| Item | Value |
| --- | --- |
| Subscription | LDS-Wessex-Production |
| Region | UK South *(inferred from VNet naming; please confirm)* |
| Virtual Network | `vnet-uks-lds-wessex-prod-01` |
| Resource Group | **TBC – please confirm target resource group** |
| Number of VMs | 3 |

## 3. Virtual Machine Specifications

All three VMs share the same compute and disk profile unless stated otherwise.

| Attribute | Specification |
| --- | --- |
| Operating System | Windows 11 *(confirm edition/image, e.g. Windows 11 Enterprise, and licensing model)* |
| VM Size (SKU) | `Standard_D4ads_v5` |
| Architecture | AMD (Ebsv5 / Dasv5 family – `a` = AMD) |
| vCPUs | 4 |
| Memory | 16 GiB |
| OS Disk | 1024 GiB (Premium SSD or as per NEL ICT standard) |
| Data Disk | 2048 GiB (Premium SSD or as per NEL ICT standard) |

### VM 1

| Attribute | Value |
| --- | --- |
| VM Name | `WSXPRODS1GW01` |
| Virtual Network | `vnet-uks-lds-wessex-prod-01` |
| Subnet | `lds-wessex-tpp-gateway-subnet` |

### VM 2

| Attribute | Value |
| --- | --- |
| VM Name | `WSXPRODS1GW02` |
| Virtual Network | `vnet-uks-lds-wessex-prod-01` |
| Subnet | `lds-wessex-tpp-gateway1-subnet` |

### VM 3

| Attribute | Value |
| --- | --- |
| VM Name | `WSXPRODS1GW03` |
| Virtual Network | `vnet-uks-lds-wessex-prod-01` |
| Subnet | **TBC – subnet must be confirmed before provisioning** |

> **Blocker:** VM 3 cannot be deployed until its subnet is confirmed.

## 4. Software Installation

NEL ICT to install the following on **all three** virtual machines:

- Standard NEL ICT software build / baseline
- S1 Gateway software

## 5. Access and Permissions

- Replicate the permissions and access configuration currently applied to the existing VM **`ISLPRODS1GW01`** *(confirm this remains the correct reference, noting the different naming prefix: ISL vs WSX)*.
- Grant access to the agreed user list *(attach named list / security groups)*.
- Ensure access permissions are consistent across all three new VMs.

## 6. Additional Requirements / Checks

- Confirm `Standard_D4ads_v5` is an approved SKU and that capacity is available in the target region/zone.
- Check reservation / RI requirements with **Geoff, DC, and Bill** before provisioning.
- Ensure all VMs are provisioned in the **LDS-Wessex-Production** subscription only.
- Ensure each VM is deployed in its designated subnet (no default / incorrect subnet placement).
- Confirm domain join, OU placement, NSG/NIC standards, backup, and monitoring align with NEL ICT production standards *(if not covered by the standard build)*.

## 7. Expected Deliverables

- Three successfully provisioned S1 Gateway virtual machines (`WSXPRODS1GW01`, `WSXPRODS1GW02`, `WSXPRODS1GW03`)
- Required OS and disk configuration (1024 GiB OS + 2048 GiB data)
- Standard ICT baseline and S1 Gateway software installed
- Network configuration completed (VNet/subnet as specified)
- Permissions replicated from `ISLPRODS1GW01` (or agreed equivalent) and applied consistently
- Confirmation of successful provisioning and access testing

## 8. Open Items (must be resolved before / during fulfilment)

1. Confirm **resource group** for the three VMs.
2. Confirm **region / availability zone** (UK South assumed).
3. Confirm **subnet for `WSXPRODS1GW03`**.
4. Confirm Windows 11 **edition/image** and **licensing**.
5. Confirm disk SKU (Premium SSD / Standard SSD / Ultra) per NEL ICT standard.
6. Attach the **agreed user / group access list**.
7. Confirm whether `ISLPRODS1GW01` is the correct permissions template for Wessex production VMs.
8. Confirm reservation decision with Geoff, DC, and Bill.

---

**Requesting team:** S1 Gateway / LDS Wessex  
**Action owner:** NEL ICT  
**Subscription:** LDS-Wessex-Production  
**VNet:** `vnet-uks-lds-wessex-prod-01`
