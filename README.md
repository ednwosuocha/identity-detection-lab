# Identity Attack & Detection Lab

## Overview
This project is a hands-on Identity Attack & Detection Lab built in a virtual Active Directory environment to combine both Identity and Access Management (IAM) and Security Operations Center (SOC) workflows. I set out to automate user lifecycle management and access reviews, then safely simulate identity-based attacks (password spraying and Kerberoasting) to build SIEM detection rules and write incident reports.

## Lab Setup & Topology

| VM | RAM (GB) | CPU Cores | Disk (GB) |
| --- | --- | --- | --- |
| Windows Server 2022 | 4 | 2 | 120 |
| Windows 11 | 5 | 2 | 120 |
| Kali Linux | 3 | 2 | 120 |
| Splunk | 8 | 4 | 120 |

## My Thought Process
- **SIEM Selection (Splunk):** Selected Splunk Enterprise over open-source alternatives to gain hands-on experience with an industry-standard platform widely deployed in enterprise SOC environments.
