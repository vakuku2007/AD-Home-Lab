# Active Directory Home Lab (VirtualBox)

A hands-on Active Directory lab built in **Oracle VirtualBox** to practice Windows Server administration, DNS/DHCP/NAT routing, automated bulk user provisioning, Group Policy Objects (GPOs), and client domain authentication.

---

## Lab Architecture

| Machine | OS | Role | Specs | Network Adapters | IP Address | DNS Server |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **DC** (`WIN-46I03NS060A`) | Windows Server 2025 (Build `10.0.26100.32230`) | Domain Controller (AD DS, DNS, DHCP, RRAS/NAT) | 8 GB RAM, 4 vCPU, 50 GB Disk | NAT (`_External_`) + Internal (`intnet` / `_Internal_`) | `172.16.0.1` / `255.255.255.0` (Internal) | `127.0.0.1` / `::1` |
| **CLIENT1** | Windows 10 Pro (Build `10.0.19045.6456`) | Domain-Joined Workstation | 4 GB RAM, 4 vCPU, 50 GB Disk | Internal (`intnet`) | DHCP (from `DC`) | `172.16.0.1` |

* **Domain Name:** `vakodomain.com`
* **Custom OUs:** `_ADMINS_`, `_USERS`
* *Note: VirtualBox's VM OS label displays "Windows Server 2022" in the manager screenshot; the installed guest OS build (`10.0.26100.32230`) is Windows Server 2025.*

---

## What I Configured

* **Virtualization & Network Isolation:** Provisioned two VirtualBox VMs connected via an **Internal Network (`intnet`)**, with a dual-NIC setup on `DC` (`_External_` NAT for internet/updates, `_Internal_` static IP for domain traffic).
* **AD DS & DNS Promotion:** Configured a static IP (`172.16.0.1`) on `DC`, installed **Active Directory Domain Services**, and promoted the server to a Domain Controller for `vakodomain.com`.
* **DHCP & RRAS (NAT):** Configured the **DHCP Server** role on `DC` to lease IP addresses to isolated `intnet` clients, and enabled **Routing and Remote Access (RRAS / NAT)** (`IP Routing Enabled: Yes`) to route internal client traffic out through `_External_`.
* **Organizational Units & Automation:** Created custom OUs (`_ADMINS_` and `_USERS`) to separate privileged accounts from standard users, and executed bulk provisioning from a dedicated admin account (`a-vgabruashvili`) instead of the built-in Administrator.
* **Group Policy Management:** Created and linked a custom GPO (`Disable-Control-Panel`) directly to the `_USERS` OU enabling **Prohibit access to Control Panel and PC settings**.
* **Domain Join & Verification:** Joined `CLIENT1` to `vakodomain.com`, authenticated with a domain account (`vakodomain\vgabruashvili`), and verified GPO application via `gpresult /r`.

---

## Automation Scripts

* [`Scripts/1_CREATE_USERS.ps1`](Scripts/1_CREATE_USERS.ps1) — Creates the `_USERS` OU and bulk-provisions enabled Active Directory accounts (`first_initial + last_name`) from [`Scripts/names.txt`](Scripts/names.txt).
  * *Note: Uses a placeholder lab password (`Password1`) strictly for this isolated local environment.*

---

## Troubleshooting & Fixes

* **Corrupted ISO Download:** Resolved a Windows installation failure caused by a corrupted ISO by re-downloading the image reliably via PowerShell `curl.exe`.
* **VM Performance Lag:** Fixed severe UI sluggishness inside VirtualBox by increasing CPU allocation from 1 core to **4 vCPUs** and installing Guest Additions on `DC`.
* **Security Posture:** Kept Windows **Core Isolation (Memory Integrity)** enabled on the host system rather than disabling kernel protections.

---

## Screenshots

### 1. VirtualBox VM Topology
![DC VM Details](Screenshots/Screenshots01-virtualbox-dc.png)
![CLIENT1 VM Details](Screenshots/Screenshots02-virtualbox-client1.png)

### 2. Domain Controller Static IP, DNS & Routing (`ipconfig /all`)
![DC Static IP](Screenshots/Screenshots03-dc-static-ip.png)

### 3. Active Directory Users and Computers (`_USERS` OU)
![ADUC _USERS OU](Screenshots/Screenshots04-ad-users-and-computers.jpg)

### 4. Group Policy Management (`Disable-Control-Panel`)
![Group Policy Settings](Screenshots/Screenshots05-group-policy-management.jpg)

### 5. Domain-Joined Workstation Verification (`whoami`)
![CLIENT1 Domain Login](Screenshots/Screenshots06-win10-domain-joined.png)

### 6. GPO Applied on Client (`gpresult /r`)
![GPO Applied Proof](Screenshots/Screenshots07-gpo-applied.png)
