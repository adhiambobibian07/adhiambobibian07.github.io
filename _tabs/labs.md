---
title: Lab Challenges
icon: fas fa-flask
order: 4
---

This section showcases hands-on lab challenges I have completed, demonstrating my practical skills in cybersecurity, cloud infrastructure, and network defense.

### Challenge 1: Azure Key Vault Access & Privilege Escalation
**Problem Statement:** 
Assess the security of an Azure environment by attempting to access confidential data stored in an Azure Key Vault. The objective was to identify misconfigurations in network access controls and Identity and Access Management (IAM) roles.

**Approach:**
1. **Reconnaissance:** Enumerated Azure resources and identified a Key Vault named `ext-contractors`.
2. **Authentication Bypass:** Exploited a compromised External Authentication Method (EAM) to bypass Multi-Factor Authentication (MFA) and log in via Azure CLI.
3. **Data Extraction:** Retrieved sensitive plaintext secrets from the Key Vault and used them to pivot to a contractor account (`josh-harvey`).
4. **Privilege Escalation:** Exploited excessive privileges to query an Azure Storage Table and exfiltrate sensitive customer payment data.

**Tools Used:**
- Azure CLI (`az login`, `az keyvault secret show`)
- PowerShell (`Connect-AzAccount`, `Get-MgUser`)
- Microsoft Graph API

**Key Lessons Learned:**
- **MFA Resilience:** Standard MFA can be bypassed if external authentication providers are misconfigured or compromised.
- **Network Security:** Firewall rules are only effective if the private network itself is secure.
- **Principle of Least Privilege:** Contractor accounts should not have overly permissive access to sensitive databases.
