# Cybersecurity Incident Response Analysis: Fortune Automotive

**MIS 517: Systems Security Management, University of Arizona (Fall 2026)**. 3-person team project.

A case study in incident analysis and security planning. A self-replicating **Trojan worm exploited a zero-day Windows vulnerability** at a multi-location auto dealership group. It flooded the network, crashed servers and workstations at random, and cost about **40 IT hours per location** to clean up. Our team assessed the breach, quantified the risk and cost, and recommended controls to stop it from happening again.

📄 **Report:** [`Fortune_Automotive_Security_Breach_Report.pdf`](Fortune_Automotive_Security_Breach_Report.pdf)
📊 **Slides:** [`Fortune_Automotive_Security_Breach_Presentation.pdf`](Fortune_Automotive_Security_Breach_Presentation.pdf)

---

## My role
- **Led the risk and cost analysis.** Built the incident cost model (200–400 IT hours, an estimated **$15K–$40K** impact) and priced three risk-acceptance options
- Rated overall risk with the **NIST SP 800-30** framework (likelihood × impact) and mapped the impact to the **CIA triad**
- Co-authored the executive report and presented the recommendation

## Root cause
Microsoft had **already released a patch** before the attack, but it was never installed. Once the worm was inside, **nothing on the network detected or contained it**.

| CIA pillar | Impact |
|---|---|
| **Availability** | High: network congestion and random crashes disrupted sales, financing and service |
| **Integrity** | At risk: abrupt crashes could corrupt data |
| **Confidentiality** | Not affected |

**Risk rating:** high likelihood + moderate-to-significant impact = **moderate-to-high** overall risk with no changes

## Recommended controls (defense in depth)

**1. Enforced patch management**
- Windows Server Update Services (WSUS) plus Group Policy to push, force and track updates
- **72-hour** deadline for critical patches and 14 days for routine updates
- 24-hour pilot group before full rollout, plus a monthly independent vulnerability scan

**2. Firewalls with IDS/IPS**
- An IPS-enabled firewall at the data center and at every dealership
- Signature-based detection for known worms, and anomaly detection for replication spikes
- Deny-by-default rules, and Windows Firewall on every PC to limit spread between machines inside each site

## Cost vs. risk options

| Option | First-year cost | Annual after | Residual risk |
|---|---|---|---|
| High risk acceptance | $9.2K–$10.8K | $4.4K–$5.6K | Moderate |
| **Medium (recommended)** | **$25.2K–$39.8K** | **$13.1K–$17.4K** | **Low–moderate** |
| Low risk acceptance | $68.2K–$117.8K | $49.3K–$87.2K | Low |

**Recommendation:** the medium option costs about as much as **one incident** in year one, and less every year after. Rollout plan: patch policy, WSUS and PC firewalls within 30 days; IPS firewalls live by day 90, after 2 weeks of detection-only tuning; monthly patch-compliance reports to management.

## Frameworks & sources
NIST SP 800-30 (risk assessment) · NIST SP 800-40 (patch management) · NIST SP 800-41 (firewalls) · NIST SP 800-61 (incident handling) · Target 2013 breach case

## Skills demonstrated
Incident analysis · Risk assessment · Cost-benefit analysis · Patch management · Network security (firewalls, IDS/IPS) · Executive communication
