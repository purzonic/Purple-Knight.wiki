Purple-Knight
Introduction

Purple Knight is a free identity security assessment tool developed by Semperis to identify security vulnerabilities, misconfigurations, and indicators of compromise in enterprise identity environments. It helps IT administrators, cybersecurity professionals, and infrastructure engineers evaluate the security posture of Microsoft Active Directory (AD), Microsoft Entra ID (formerly Azure Active Directory), and Okta.

The primary purpose of Purple Knight is to detect weaknesses that could allow attackers to compromise user accounts, escalate privileges, gain unauthorized access, or move laterally across an organization's IT infrastructure. The application performs security assessments using two main types of indicators: Indicators of Exposure (IOEs), which identify insecure configurations and potential attack paths, and Indicators of Compromise (IOCs), which help detect suspicious activity and evidence of potential security breaches.

Purple Knight automates numerous security checks and generates a comprehensive assessment report containing an overall security score, identified risks, and actionable remediation recommendations. Its findings help administrators understand which vulnerabilities require immediate attention and how individual configuration weaknesses affect the organization's identity security.

The application also provides security insights associated with the MITRE ATT&CK framework, helping security teams understand how detected weaknesses relate to recognized adversary tactics and techniques.

Purple Knight is particularly useful for Active Directory security audits, hybrid identity assessments, infrastructure hardening, and periodic security reviews. IT teams can use it to establish a security baseline, investigate suspicious configurations, prioritize remediation activities, and verify improvements through subsequent assessments. Its graphical interface simplifies the assessment process without requiring administrators to manually execute individual security checks.

How to Perform an Active Directory Security Assessment with Purple Knight

Purple Knight provides an automated approach to Active Directory security auditing, allowing administrators to identify misconfigurations, excessive privileges, weak authentication settings, and other security weaknesses. The assessment process begins by obtaining and extracting the application package on a designated Windows workstation or administrative system with network connectivity to the target identity environment.

After launching the application, administrators select the environment to assess, configure the available assessment options, and review the security indicators included in the scan. Depending on the selected environment, Purple Knight can evaluate on-premises Active Directory, Microsoft Entra ID, and Okta. Appropriate network connectivity and permissions must be available for the selected assessment operations.

The application executes its security checks and collects information required to evaluate the configured identity environment. These checks cover areas such as privileged accounts, delegation settings, authentication security, domain configuration, Group Policy, and other identity infrastructure components.

For example, an administrator can use an Active Directory assessment to identify inactive privileged accounts, risky delegation configurations, or weak security settings that could facilitate privilege escalation. Each detected issue is presented as a separate security indicator with relevant technical details.

When the assessment finishes, Purple Knight generates a security report containing an overall score and categorized findings. Administrators can examine individual indicators, identify affected objects, understand associated risks, and review recommended corrective actions.

For reliable results, IT teams should execute assessments regularly and retain previous reports for comparison. This approach helps detect configuration drift, evaluate infrastructure hardening efforts, and maintain a consistent Active Directory security baseline.

Purple Knight Security Reports, Vulnerability Detection, and Remediation

The Purple Knight security report is the primary resource for analyzing assessment results and planning improvements to an organization's identity security posture. It presents an overall security score alongside detailed findings for the evaluated environments, helping administrators understand the distribution and severity of identified security weaknesses.

Security indicators are organized into categories that cover different aspects of identity infrastructure protection. Each indicator describes a specific condition, explains its security implications, and provides information that helps administrators investigate the affected configuration. The distinction between Indicators of Exposure and Indicators of Compromise is particularly important: exposure findings highlight weaknesses that could be exploited, while compromise indicators identify suspicious conditions that may require further investigation.

Purple Knight also provides remediation guidance that helps IT specialists translate assessment findings into practical security improvements. For example, when a report identifies an unnecessarily privileged account, administrators can investigate its ownership, verify whether elevated permissions are required, and remove excessive privileges through established change-management procedures.

Another practical scenario involves insecure delegation settings. Administrators can examine the affected accounts and services, determine whether the configuration is operationally necessary, and implement safer delegation policies where appropriate.

Findings can also be considered in the context of MITRE ATT&CK, providing additional insight into the techniques associated with particular security weaknesses. This helps security teams connect technical configuration problems with broader attack scenarios and prioritize defensive measures.

After implementing corrective changes, administrators should run another assessment to validate the results. Comparing successive reports makes it possible to track improvements, identify unresolved findings, and detect newly introduced risks.

For enterprise IT operations, this assessment-remediation-validation cycle supports continuous security improvement, strengthens Active Directory protection, reduces identity-related attack surfaces, and provides measurable insight into hybrid identity security.