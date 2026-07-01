# Suricata Alert Analysis Incident Report

## Investigation Details

| Field | Value |
|-------|-------|
| Status | ✅ Completed |
| Severity | High |
| Classification | True Positive |
| Detection Source | Suricata IDS |
| Primary Tools | Suricata, Wireshark, Kali Linux |

**Analyst:** Hammed Gado

**Date:** June 2026

**Status:** Completed

**Case ID:** SOC-HL-003
---

## Table of Contents

1. Executive Summary
2. Incident Overview
3. Analysis Environment
4. Alert Summary
5. Investigation Timeline
6. Technical Analysis
7. Indicators of Compromise (IOCs)
8. Findings
9. Incident Classification
10. Recommendations
11. Conclusion
12. Lessons Learned


## 1. Executive Summary

This investigation analyzed a network traffic capture using Suricata and Wireshark to validate intrusion detection alerts generated from suspicious network activity. Suricata identified multiple alerts associated with the **LandUpdate808** exploit kit, including a DNS lookup for the domain **hillcoweb.com** and a TLS Server Name Indication (SNI) containing the same domain.

The investigation confirmed that the internal host **10.6.13.133** queried the internal DNS server **10.6.13.3** for **hillcoweb.com**, which resolved to the external IP address **67.217.228.199**. Subsequent packet analysis identified a TLS Client Hello containing **hillcoweb.com** in the Server Name Indication (SNI) extension, validating the corresponding Suricata alert.

Based on the evidence collected from both Suricata and Wireshark, the alerts were classified as **True Positives** with **High Confidence**. The investigation demonstrates the process of correlating intrusion detection alerts with packet-level evidence to verify suspicious network activity.


## 2. Incident Overview

**Incident Title:** Suricata Alert Analysis – LandUpdate808 Investigation

**Incident Type:** Suspicious Network Communication

**Severity:** High

**Detection Source:** Suricata Intrusion Detection System (IDS)

**Analysis Tools:**

* Suricata
* Wireshark
* Kali Linux

**Objective:**
Investigate Suricata alerts generated from a packet capture (PCAP), validate the alerts using Wireshark, determine whether the activity represents a true or false positive, and document the findings in a professional incident report.

**Case Summary:**
During analysis of the provided PCAP, Suricata generated multiple alerts related to the domain **hillcoweb.com**, including DNS lookup and TLS Server Name Indication (SNI) detections associated with the **LandUpdate808** exploit kit. Packet-level analysis in Wireshark confirmed the DNS query, successful domain resolution, and subsequent TLS connection containing the same domain in the SNI field, validating the alerts as true positives.


## 3. Analysis Environment

| Component             | Details                                   |
| --------------------- | ----------------------------------------- |
| Host Operating System | macOS                                     |
| Virtual Machine       | Kali Linux                                |
| IDS Platform          | Suricata                                  |
| Packet Analysis Tool  | Wireshark                                 |
| Dataset               | 2025-06-13 Traffic Analysis Exercise PCAP |
| Ruleset               | Emerging Threats (ET Open)                |
| Log Files Analyzed    | `fast.log`, `eve.json`, `suricata.log`    |
| Protocols Observed    | DNS, TCP, TLS                             |


## 4. Alert Summary

Suricata generated multiple alerts during analysis of the network traffic capture. While several informational alerts were observed, the investigation focused on two high-priority alerts associated with the **LandUpdate808** exploit kit.

### Primary Alerts Investigated

| Alert                                             | Priority | Status       |
| ------------------------------------------------- | -------- | ------------ |
| ET EXPLOIT_KIT LandUpdate808 Domain in DNS Lookup | High     | Investigated |
| ET EXPLOIT_KIT LandUpdate808 Domain in TLS SNI    | High     | Investigated |

### Additional Alerts Observed

* ET INFO Observed DNS Query to Commonly Abused Cloudflare Domain
* ET INFO Windows PowerShell User-Agent Usage
* ET INFO Microsoft Connection Test
* SURICATA HTTP Response Excessive Header Repetition
* SURICATA STREAM Excessive Retransmissions
* SURICATA Ethertype Unknown

The investigation prioritized the two **LandUpdate808** alerts because they indicated potential communication with a known suspicious domain. These alerts were validated through packet-level analysis using Wireshark.


## 5. Investigation Timeline

| Time | Event                                                                                                                                                                                         | Evidence             |
| ---- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------- |
| 1    | Suricata analyzed the provided PCAP and generated multiple IDS alerts.                                                                                                                        | `fast.log`           |
| 2    | The alert **ET EXPLOIT_KIT LandUpdate808 Domain in DNS Lookup** identified a suspicious DNS request for **hillcoweb.com**.                                                                    | Suricata Alert       |
| 3    | Wireshark confirmed that the internal host **10.6.13.133** sent a DNS query to the DNS server **10.6.13.3** requesting the IP address for **hillcoweb.com**.                                  | DNS Query Packet     |
| 4    | The DNS server successfully resolved **hillcoweb.com** to **67.217.228.199**.                                                                                                                 | DNS Response Packet  |
| 5    | The internal host initiated a TCP connection to **67.217.228.199** over destination port **443 (HTTPS)**.                                                                                     | TCP Connection       |
| 6    | During the TLS Client Hello, the Server Name Indication (SNI) extension contained **hillcoweb.com**, triggering the second Suricata alert **ET EXPLOIT_KIT LandUpdate808 Domain in TLS SNI**. | TLS Handshake        |
| 7    | Packet-level analysis confirmed that both Suricata alerts accurately reflected the observed network activity.                                                                                 | Wireshark Validation |
| 8    | Based on the collected evidence, the alerts were classified as **True Positives** with **High Confidence**.                                                                                   | Analyst Conclusion   |


## 6. Technical Analysis

### 6.1 DNS Alert Validation

Suricata generated the alert **ET EXPLOIT_KIT LandUpdate808 Domain in DNS Lookup**, indicating that a host on the network attempted to resolve a domain associated with suspicious activity.

Packet analysis in Wireshark confirmed that the internal host **10.6.13.133** sent a DNS query to the internal DNS server **10.6.13.3** requesting the IP address for **hillcoweb.com**. The DNS server successfully responded with the IP address **67.217.228.199**, confirming that the domain resolution completed successfully.

This evidence validated the Suricata DNS alert and demonstrated that the endpoint attempted to locate an external host associated with the detected signature.

**Evidence**

* Internal Host: `10.6.13.133`
* DNS Server: `10.6.13.3`
* Domain: `hillcoweb.com`
* Resolved IP Address: `67.217.228.199`

**Supporting Evidence:** `Screenshots/02-dns-query.png` and `Screenshots/03-dns-response.png`

**Analyst Assessment:** The DNS alert is a **True Positive** because the packet capture confirms the DNS request and successful response exactly as reported by Suricata.

---

### 6.2 TLS Alert Validation

Following the DNS resolution, the endpoint initiated an HTTPS connection to the resolved IP address **67.217.228.199** over TCP port **443**.

Inspection of the TLS Client Hello packet revealed that the **Server Name Indication (SNI)** extension contained the hostname **hillcoweb.com**. This directly matched the Suricata alert **ET EXPLOIT_KIT LandUpdate808 Domain in TLS SNI**.

The presence of the suspicious domain within the TLS handshake demonstrates that the endpoint attempted encrypted communication with the resolved destination, providing independent validation of the IDS detection.

**Evidence**

* Destination IP: `67.217.228.199`
* Destination Port: `443`
* Protocol: TLS
* Server Name Indication (SNI): `hillcoweb.com`

**Supporting Evidence:** `Screenshots/04-tls-sni.png`

**Analyst Assessment:** The TLS alert is a **True Positive** because the packet capture confirms that the client presented **hillcoweb.com** within the TLS SNI extension, matching the Suricata detection.


## 7. Indicators of Compromise (IOCs)

The following Indicators of Compromise (IOCs) were identified during the investigation.

| IOC Type            | Value                                             | Description                                            |
| ------------------- | ------------------------------------------------- | ------------------------------------------------------ |
| Internal Host       | `10.6.13.133`                                     | Endpoint that initiated the suspicious activity        |
| DNS Server          | `10.6.13.3`                                       | Internal DNS server that resolved the malicious domain |
| Domain              | `hillcoweb.com`                                   | Domain associated with the Suricata exploit kit alerts |
| External IP Address | `67.217.228.199`                                  | IP address returned during DNS resolution              |
| Protocols           | DNS, TCP, TLS                                     | Network protocols observed during the investigation    |
| Destination Port    | `443`                                             | HTTPS communication                                    |
| Suricata Rule       | ET EXPLOIT_KIT LandUpdate808 Domain in DNS Lookup | Triggered during DNS resolution                        |
| Suricata Rule       | ET EXPLOIT_KIT LandUpdate808 Domain in TLS SNI    | Triggered during TLS Client Hello                      |


## 8. Findings

The investigation confirmed that the internal endpoint **10.6.13.133** initiated communication with the domain **hillcoweb.com**, which was identified by the Suricata Emerging Threats ruleset as suspicious.

Wireshark analysis verified the complete sequence of events. The endpoint first queried the internal DNS server (**10.6.13.3**) to resolve the domain. The DNS server responded with the external IP address **67.217.228.199**, after which the endpoint established an HTTPS connection to the resolved address.

During the TLS Client Hello, the Server Name Indication (SNI) extension contained **hillcoweb.com**, directly matching the Suricata detection rule. Packet-level validation confirmed that both the DNS and TLS alerts accurately represented the observed network activity.

No conflicting evidence was identified during the investigation. Based on the available packet capture and IDS evidence, the alerts were determined to be valid detections of suspicious network communication.


## 9. Incident Classification

**Classification:** True Positive

**Severity:** High

**Confidence Level:** High

### Justification

The investigation confirmed the validity of the Suricata alerts through independent packet analysis using Wireshark. Evidence showed that the internal host successfully resolved the suspicious domain **hillcoweb.com**, received the IP address **67.217.228.199**, and initiated an encrypted HTTPS connection containing the same domain within the TLS Server Name Indication (SNI) extension.

The consistency between the Suricata alerts and the packet-level evidence supports the conclusion that the detections accurately represent the observed network activity.


## 10. Recommendations

Based on the findings of this investigation, the following actions are recommended:

1. Isolate the affected endpoint (**10.6.13.133**) for further forensic analysis.
2. Block communication with **hillcoweb.com** and **67.217.228.199** using firewall, DNS filtering, or web filtering controls.
3. Review endpoint logs for evidence of malware execution, persistence mechanisms, or unauthorized PowerShell activity.
4. Search SIEM and IDS logs for additional hosts communicating with the identified indicators of compromise.
5. Perform additional endpoint investigation, including malware scanning and forensic analysis, to determine whether the suspicious network activity resulted from malware execution or another source.
6. Continue monitoring for recurring DNS requests or TLS connections involving the identified domain or IP address.


## 11. Conclusion

This investigation demonstrated the process of validating intrusion detection alerts using packet-level analysis. Suricata successfully detected suspicious DNS and TLS activity associated with **hillcoweb.com**, and Wireshark analysis confirmed each stage of the communication.

By correlating IDS alerts with DNS queries, DNS responses, and TLS handshake data, the investigation verified that the alerts were legitimate and accurately reflected the observed network behavior. This analysis reinforced the importance of combining automated detection with manual validation to reduce false positives and improve confidence in incident response.

The completed investigation provides a repeatable workflow for validating Suricata alerts and demonstrates practical skills in network traffic analysis, IDS alert triage, packet inspection, and incident documentation.


## 12. Lessons Learned

This investigation demonstrated the importance of validating IDS alerts using packet-level evidence rather than relying solely on automated detections.

Key skills demonstrated:

- Suricata alert analysis
- IDS rule validation
- DNS investigation
- TLS handshake analysis
- Packet correlation
- IOC identification
- Incident documentation