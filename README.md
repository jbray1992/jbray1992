**Cloud/DevOps engineer.** I build, run and secure cloud platforms on AWS and Microsoft 365, with a focus on security and identity. I also run [Hartz Holdings LLC](https://hartzholdings.com), my consulting company.

CISSP | CCSP | CISA | AWS Certified Security - Specialty | AWS Certified Solutions Architect - Professional | Microsoft Certified: Identity and Access Administrator Associate (SC-300)

## What I do

- **AWS platforms.** I build and run multi-account AWS environments. That includes upgrading Control Tower and Landing Zone Accelerator, writing infrastructure in Terraform and CloudFormation, segmenting networks, and patching and rebuilding servers. My current work includes AWS GovCloud at DoD Impact Levels 4 and 5.
- **DevOps.** I build CI/CD pipelines in GitLab and GitHub Actions and automate with Python and PowerShell. The GitLab pipelines I set up sign in to AWS with short-lived credentials instead of stored keys.
- **Security.** I set up threat detection and vulnerability scanning with GuardDuty, Inspector and Security Hub, cut IAM permissions down to least privilege, encrypt data with KMS, and fix critical findings.
- **Identity and Microsoft 365.** I review Microsoft Entra ID environments, plan and test Conditional Access and Intune controls, and built a weekly sign-in review in PowerShell and Microsoft Graph that maps every finding to a NIST control.
- **Compliance.** NIST SP 800-53, the HIPAA Security Rule and SOC 2. I map security requirements to controls and document the risks and gaps for leadership.

## Projects you can read

- **[Healthcare Security Platform](https://github.com/jbray1992/healthcare-security-platform)** (AWS, Terraform, Python). A patient records API aligned to HIPAA technical safeguards. Each sensitive field is encrypted with its own AES-256-GCM key, protected by AWS KMS. Amazon Bedrock Guardrails mask personal details in clinical notes, and a record is not saved if that filter cannot run. The README also lists what a production version would still need.
- **[Hybrid Identity Lab](https://github.com/Hartz-Holdings-LLC/hybrid-identity-lab)** (Azure, PowerShell). On-premises Active Directory on Azure VMs, synced to Microsoft Entra ID with Entra Cloud Sync. Neither server has a public IP, and admin access goes through Azure Bastion. Includes the step-by-step build guide, the scripts and the exported ARM template. [Read the write-up](https://hartzholdings.com/labs/hybrid-identity-lab).

Each project has a written guide. Read how it was built, then ask me about any step.

## Contact

- Consulting and contract work: [hartzholdings.com](https://hartzholdings.com)
- Email: jordan.bray@hartzholdings.com
- LinkedIn: [linkedin.com/in/jordan-p-bray-sr-116880279](https://www.linkedin.com/in/jordan-p-bray-sr-116880279)
