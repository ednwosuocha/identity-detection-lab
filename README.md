# Identity Attack & Detection Lab

## Overview
This project is a work in progress hands-on Identity Attack & Detection Lab in a virtual Active Directory environment to combine both Identity and Access Management (IAM) and Security Operations Center (SOC) workflows. I plan to safely simulate identity-based attacks (password spraying and Kerberoasting) to build SIEM detection rules and write incident reports.

## Lab Setup & Network Design

| VM | Role | IP Address | RAM (GB) | CPU Cores | Disk (GB) |
|---|---|---|---|---|---|
| Windows Server 2022 | Domain controller | 192.168.100.3 | 4 | 2 | 120 |
| Windows 11 | Domain client | 192.168.100.141 | 5 | 2 | 120 |
| Kali Linux | Attacker | 192.168.100.235 | 3 | 2 | 120 |
| Splunk | SIEM | 192.168.100.67 | 8* | 4* | 120 |

*The numbers for Splunk are estimates since Splunk doesn't publish a lab minimum. 

**Network Design:**
- Network range: 192.168.100.0/24, subnet mask 255.255.255.0
- The four VMs will run on an isolated VirtualBox Internal Network so when I use Kali for attack traffic, it won't affect my home network.
- To allow my VMs to reach the internet, I will use a NAT adapter and will turn it off when I don't need it.
- Addresses are set statically because Internal Network has no DHCP, and the domain controller provides DNS for the domain.

## My Thought Process
**Splunk:**
- Selected Splunk over open-source alternatives like Wazuh to gain hands-on experience with an industry-standard platform widely deployed in enterprise SOC environments.
- I chose to use the 60-day Enterprise Trial instead of Splunk Free because Splunk Free doesn't allow me to use the alerting feature.
- I plan on installing the trial last to make sure I have enough time to do everything. 

**Others:**
- Since this is my first project, I chose to use Server with Desktop Experience over Server Core.
- To decide the size of my 4 VMs, i found the standard requirements of 3 of them, (Windows Server, Windows 11, Kali) and for Splunk, I am using an estimate.

## Build Steps
**Step 1: Domain Controller**
- Created the DC01 VM in VirtualBox (Server 2022, Desktop Experience)
- Set adapter 1 to NAT and adapter 2 to Internal Network `labdnet`
- Renamed the server to DC01 and set the static IP 192.168.100.3 on the internal adapter
- Installed the AD DS role and promoted DC01 to a domain controller in a new forest,`lab.local`
- Took a snapshot (clean AD promoted) as a rollback point

## Attacks and Detections
Planned

## Problems and Fixes
- **Problem 01:** VirtualBox's New VM wizard did nothing when I clicked Finish.
  - **Fix 01:** Closed VirtualBox and reopened it with Run as administrator, then recreated the VM.

## What I Learned
