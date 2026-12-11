---
layout: page
title: Projects
permalink: /projects/
---
<div class="page-wrap">
{% include tabnav.html %}
<div class="project-grid">
  <div class="project-card">
  <h4>AWS Incident Investigation: Abused IAM Key and Public S3 Bucket</h4>
  <p class="project-tags">Splunk · SPL · AWS CloudTrail · S3 · IAM · MITRE ATT&CK</p>
  <p>SOC-style investigation of Splunk's BOTS v3 dataset. Traced an IAM access key tested from four IPs (629 of 646 calls denied) to its disablement 20 minutes later, then a no-MFA console session that granted READ and WRITE on an S3 bucket to everyone. Includes a UTC timeline, screenshot proof, response steps, and three detection searches for public bucket ACLs, multi-IP key abuse, and console logins without MFA.</p>
  <a href="https://github.com/Amaalim1/aws-iam-key-abuse-public-s3-bucket">View on GitHub →</a>
</div>
  <div class="project-card">
  <h4>Detection as Code: Sigma to Sentinel Pipeline</h4>
  <p class="project-tags">Sigma · KQL · Microsoft Sentinel · GitHub Actions · Python · MITRE ATT&CK</p>
  <p>CI/CD pipeline that treats detections like software. Sigma rules are linted, unit-tested against true and false positive events, converted to KQL with pySigma, and deployed to Microsoft Sentinel as scheduled analytics rules through GitHub Actions using passwordless OIDC. Includes six ATT&CK-mapped Windows detections and setup docs.</p>
  <a href="https://github.com/Amaalim1/detection-as-code">View on GitHub →</a>
</div>
<div class="project-card">
  <h4>IAM Lifecycle: Joiner, Mover, Leaver</h4>
  <p class="project-tags">Entra ID · Microsoft Graph · PowerShell · KQL · Microsoft Sentinel</p>
  <p>Step-by-step identity lifecycle runbooks for onboarding, role changes, and offboarding, with Graph PowerShell automation, Mermaid diagrams, and KQL detections for privilege creep and leaver sign-ins, mapped to NIST CSF, ISO 27001, and CIS Controls.</p>
  <a href="https://github.com/Amaalim1/iam-lifecycle-jml">View on GitHub →</a>
</div>
<div class="project-card">
  <h4>Cloud Detection Lab (floci)</h4>
  <p class="project-tags">AWS · Docker · IAM · S3 · MITRE ATT&CK</p>
  <p>Local AWS emulation lab built on floci, simulating IAM misconfiguration, public S3 exposure, and a full attack chain (discovery → exfiltration → persistence) mapped to MITRE ATT&CK Cloud techniques.</p>
  <a href="https://github.com/Amaalim1/Floci-Lab">View on GitHub →</a>
</div>
<div class="project-card">
  <h4>AI-Powered Cyber Threat Intelligence Knowledge Base</h4>
  <p class="project-tags">Python · Streamlit · ChromaDB · FastAPI · GPT-4o-mini</p>
  <p>RAG-powered analyst portal ingesting from six threat intel sources (MITRE ATT&CK, NVD/CVE, AlienVault OTX, URLhaus, Blocklist.de, CrowdSec) with keyword search and Quick Insight views.</p>
  <a href="https://github.com/Amaalim1/cyber-Threat-Intelligence-kb">View on GitHub →</a>
</div>
<div class="project-card">
  <h4>KQL Detection Query Library</h4>
  <p class="project-tags">KQL · Microsoft Sentinel · Defender XDR · MITRE ATT&CK</p>
  <p>Detection queries for Microsoft Sentinel and Defender XDR mapped to MITRE ATT&CK tactics, documented with detection rationale and false positive considerations.</p>
  <a href="https://github.com/Amaalim1/kql-detection-library">View on GitHub →</a>
</div>
<div class="project-card">
  <h4>Detection Engineering</h4>
  <p class="project-tags">Sigma · Detection Logic · Documentation</p>
  <p>Sigma rules and detection logic for common attack techniques, documented with rationale and testing notes.</p>
  <a href="https://github.com/Amaalim1/detection-engineering">View on GitHub →</a>
</div>
<div class="project-card">
  <h4>Detection with Wazuh</h4>
  <p class="project-tags">Wazuh · SIEM · Alerting</p>
  <p>SIEM detection rules and alerting configured in a Wazuh lab environment.</p>
  <a href="https://github.com/Amaalim1/Detection-With-Wazuh">View on GitHub →</a>
</div>
<div class="project-card">
  <h4>Creating Threat Detection Use Case</h4>
  <p class="project-tags">Detection Use Cases · Documentation</p>
  <p>Structured detection use case development, from requirement through detection logic.</p>
  <a href="https://github.com/Amaalim1/Creating-Threat-Detection-Use-Case">View on GitHub →</a>
</div>
<div class="project-card">
  <h4>Windows Privilege Escalation with PowerSploit</h4>
  <p class="project-tags">PowerShell · PowerSploit · Windows</p>
  <p>Privilege escalation techniques on Windows explored using PowerSploit in a lab environment.</p>
  <a href="https://github.com/Amaalim1/Windows-privilege-escalation-with-PowerSploit">View on GitHub →</a>
</div>
<div class="project-card">
  <h4>PowerShell Windows Reverse Shell</h4>
  <p class="project-tags">PowerShell · Windows</p>
  <p>Reverse shell techniques implemented and tested in PowerShell.</p>
  <a href="https://github.com/Amaalim1/PowerShell-Windows-Reverse-Shell">View on GitHub →</a>
</div>
<div class="project-card">
  <h4>Hacking Jenkins Server</h4>
  <p class="project-tags">Jenkins · Exploitation</p>
  <p>Exploitation of a vulnerable Jenkins server in a controlled lab environment.</p>
  <a href="https://github.com/Amaalim1/Hacking-Jenkins-Server">View on GitHub →</a>
</div>
<div class="project-card">
  <h4>Pygoat Project</h4>
  <p class="project-tags">Python · Vulnerable App</p>
  <p>Exploitation practice against Pygoat, a deliberately vulnerable Django application.</p>
  <a href="https://github.com/Amaalim1/Pygoat-Project">View on GitHub →</a>
</div>
</div>
<p style="margin-top:30px;">See all repositories on <a href="https://github.com/Amaalim1?tab=repositories">GitHub →</a></p>
</div>
