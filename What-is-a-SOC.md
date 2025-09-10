# What is a SOC? — A one-page primer

**TL;DR:**  
A Security Operations Center (SOC) is the team and tooling that detect, investigate, and respond to security incidents. It’s the organization’s alarm room — constant vigilance, fast decisions, and playbooks that stop breaches before they become disasters.

## What a SOC does
1. **Detect** — Collect logs and telemetry from endpoints, networks, cloud, and apps. Use SIEMs to surface suspicious activity.  
2. **Investigate** — Triage alerts, validate incidents, gather context (host, user, timeline).  
3. **Contain & Remediate** — Isolate affected systems, remove attacker access, and apply fixes.  
4. **Recover & Review** — Restore services safely and perform post-incident analysis to prevent recurrence.

## Typical roles
- **SOC Analyst (L1):** Monitor alerts, escalate verified incidents. Entry-level role; strong on judgment and process.  
- **SOC Analyst (L2/L3):** Deep investigation, hunting, and remediation ownership.  
- **Incident Responder:** Lead containment and forensics during major incidents.  
- **Threat Hunter / Threat Intel:** Proactively search for stealthy adversaries; build detection rules.  
- **SOC Engineer:** Maintain SIEM, logging pipelines, alert tuning, automations.

## Common tools & signals
- **SIEMs:** Splunk, Elastic, Azure Sentinel — centralize logs and alerts.  
- **Endpoint tools:** EDR (CrowdStrike, Carbon Black) for process/network forensic data.  
- **Network tools:** IDS/IPS, firewalls, packet captures (Wireshark).  
- **Signals to watch:** anomalous logins, large data transfers, privilege escalations, new persistence mechanisms.

## Why SOC roles are entry points
- Employers need human operators to validate automated alerts. SOC gives you real exposure to enterprise systems, playbooks, and the TL;DR of attack paths — exactly the practical experience one will later leverage for pentesting or consulting.

## Quick SOC playbook (L1 checklist)
1. Validate alert → confirm source and time.  
2. Enrich with context (user, host, process, network).  
3. Escalate if confirmed: tag priority + attach evidence.  
4. Contain (isolate host or user) according to playbook.  
5. Document timeline and actions. 6. Follow up: root cause & remediation steps.

---

**Sources / further reading:** SANS intro materials, MITRE ATT&CK, OWASP Top 10, vendor docs (Splunk, CrowdStrike).  

