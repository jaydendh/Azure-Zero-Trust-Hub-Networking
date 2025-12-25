# Azure Zero Trust Hub-and-Spoke Network

## 📌 Project Overview

This project demonstrates how to design and deploy a **Zero Trust–aligned hub-and-spoke network architecture in Microsoft Azure** using **Azure Free Trial–safe resources only**.

The environment enforces **private-only administration**, **explicit traffic control**, and **cost-aware cloud design**, making it suitable for **Cloud Engineering** and **Cloud Security Engineering** portfolios.


::contentReference[oaicite:0]{index=0}


---

## 🔐 Security Controls Implemented

| Control | Description |
|------|------------|
| Zero Public IPs | VM deployed without a public IP |
| Bastion Access | SSH access via Azure Bastion only |
| NSG Enforcement | Subnet-level deny-by-default rules |
| Explicit Internet Deny | Internet traffic explicitly blocked |
| Least Privilege | Minimal access paths enforced |

---

## 💰 Cost & Free Tier Strategy

- B-series burstable VM
- Single VM deployment
- Bastion deployed temporarily
- Auto-shutdown enabled
- Resource group deleted after validation

> This project was intentionally designed to remain within **Azure Free Trial constraints**.

---

## 🛠️ Build Process (High-Level)

1. Create a resource group
2. Create hub VNet with Azure Bastion subnet
3. Create spoke VNet with application subnet
4. Peer hub and spoke VNets
5. Apply NSG to spoke subnet (Zero Trust rules)
6. Deploy Ubuntu VM with **no public IP**
7. Deploy Azure Bastion in hub VNet
8. Connect to VM via Bastion (SSH)
9. Validate no internet exposure
10. Tear down resources to avoid charges

---

## 🐧 Ubuntu VM Configuration

| Setting | Value |
|------|------|
| OS | Ubuntu Server 22.04 LTS |
| VM Size | Smallest available B-series |
| Authentication | SSH public key |
| Admin Access | Azure Bastion only |
| Public IP | None |

---

## 🧪 Validation Evidence

- VM overview showing **Public IP: None**
- NSG inbound rules explicitly denying Internet traffic
- Bastion SSH session to Ubuntu VM
- Private IP verification using `ip a`
- Successful outbound access via `apt update`

---

## 🐞 Issues & Lessons Learned

### Issue 1: `Standard_B1s` VM Size Not Available
**Problem:**  
The `Standard_B1s` VM size was not available in the Azure Free Trial subscription.

**Resolution:**  
Selected the smallest available **B-series burstable VM** (e.g., B2s or B2ts_v2) in the selected region.

---

### Issue 2: `AzureBastion` Service Tag Missing in NSG
**Problem:**  
The `AzureBastion` service tag did not appear as an option when creating NSG rules.

**Resolution:**  
Used the `VirtualNetwork` service tag for SSH access and explicitly denied Internet traffic. Bastion connectivity functioned correctly via VNet peering.

---

### Issue 3: Avoiding Accidental Public IP Assignment
**Problem:**  
Azure defaults to assigning a public IP during VM creation.

**Resolution:**  
Explicitly set **Public IP = None** during VM deployment and validated post-creation.

---

### Issue 4: Bastion SSH Without Public IP
**Problem:**  
Concern that SSH would fail without a public IP.

**Resolution:**  
Confirmed Azure Bastion operates entirely over private network paths within peered VNets.

---

### Issue 5: Cost Control in Free Trial
**Problem:**  
Risk of exceeding Azure Free Trial credits.

**Resolution:**  
Enabled auto-shutdown, used the smallest VM size, deployed Bastion temporarily, and deleted all resources after validation.

---

## 📚 Key Takeaways

- Zero Trust networking can be implemented without premium services
- Private-only administration is achievable with native Azure tooling
- Cost-aware cloud design is a critical engineering skill
- Network fundamentals matter more than tool complexity




