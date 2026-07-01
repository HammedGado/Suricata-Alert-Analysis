# Indicators of Compromise (IOC) List

## Case Information

| Field          | Value                                                 |
| -------------- | ----------------------------------------------------- |
| Case ID        | SOC-HL-003                                            |
| Investigation  | Suricata Alert Analysis – LandUpdate808 Investigation |
| Analyst        | Hammed Gado                                           |
| Status         | Completed                                             |
| Classification | True Positive                                         |

---

## Network Indicators

| IOC Type            | Value            | Description                                           |
| ------------------- | ---------------- | ----------------------------------------------------- |
| Internal Host       | `10.6.13.133`    | Endpoint that initiated the suspicious activity       |
| DNS Server          | `10.6.13.3`      | Internal DNS server that processed the DNS request    |
| Domain              | `hillcoweb.com`  | Suspicious domain identified during the investigation |
| External IP Address | `67.217.228.199` | IP address returned by DNS resolution                 |
| Destination Port    | `443`            | HTTPS communication                                   |
| Protocols           | DNS, TCP, TLS    | Protocols observed during the investigation           |

---

## Detection Indicators

| Detection Source | Indicator                                         |
| ---------------- | ------------------------------------------------- |
| Suricata         | ET EXPLOIT_KIT LandUpdate808 Domain in DNS Lookup |
| Suricata         | ET EXPLOIT_KIT LandUpdate808 Domain in TLS SNI    |

---

## Investigation Outcome

| Item                     | Result            |
| ------------------------ | ----------------- |
| DNS Query Validated      | ✅ Yes             |
| DNS Response Validated   | ✅ Yes             |
| TLS SNI Validated        | ✅ Yes             |
| Suricata Alert Validated | ✅ Yes             |
| Overall Assessment       | **True Positive** |
| Confidence Level         | **High**          |

---

## Recommended Actions

* Block communication with `hillcoweb.com`.
* Block outbound communication to `67.217.228.199`.
* Investigate endpoint `10.6.13.133` for additional indicators of compromise.
* Search enterprise logs for additional systems communicating with the identified domain or IP address.
* Continue monitoring for recurring DNS or TLS activity involving these indicators.
