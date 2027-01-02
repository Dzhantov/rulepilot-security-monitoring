# CASE-001 — Production Bot Investigation

## Case Summary

| Field | Value |
|---|---|
| Investigation date | January 2, 2027 |
| Analyst | Teodor Dzhantov |
| Environment | RulePilot.app — Production (Vercel) |
| Investigation type | Web traffic triage and bot attribution |
| Time window | 09:00–09:35 EET (07:00–07:35 UTC) |
| Classification | Benign activity — no security incident identified |
| Severity | Low (analyst assessment) |
| Attribution confidence | High for association with PetalBot infrastructure |
| Disposition | Close investigation; continue routine monitoring |

## 1. Executive Summary

During a routine review of production request logs, I identified two requests to the public `/legal/subprocessors` page with a User-Agent claiming to be PetalBot. The requests were served through Vercel's Singapore edge region. Because the route was not immediately apparent through normal site navigation, I investigated whether the activity represented unauthorized resource discovery or legitimate automated crawling.

By correlating Vercel Firewall traffic, IP addresses, autonomous system information, DNS records, TLS fingerprints and external reputation data, I found evidence consistent with legitimate search-engine crawling. No malicious behavior or unauthorized disclosure was identified in the two requests reviewed. No blocking or escalation was recommended based on the available evidence.

## 2. Scope and Initial Observation

- Application: `www.rulepilot.app`
- Target path: `/legal/subprocessors`
- HTTP method: GET
- Observed HTTP status: 200 OK
- WAF action: Allow
- Reported cache status: HIT
- Claimed client: PetalBot
- Source candidates: `114.119.129.14` and `114.119.153.132`

The page contains public legal information concerning subprocessors. I verified that it is intended for public access, rather than a protected administrative resource. Direct navigation to a public page by URL is not, on its own, evidence of an authorization vulnerability.

A separate request to the landing page claiming to be ForestEngine, with a Frankfurt edge region, was observed at 09:13:50 EET. It was excluded from this case because its relationship to the PetalBot traffic was not established.

## 3. Event Timeline

All local times below are EET (UTC+2). Chart times are approximate.

| Time (EET) | Source | Observation |
|---|---|---|
| 09:03:03.672 | Vercel Request Logs | GET /legal/subprocessors, HTTP 200, claimed PetalBot User-Agent |
| Approximately 09:03 | Vercel Firewall Traffic | One allowed request to /legal/subprocessors from 114.119.129.14 |
| Approximately 09:04 | Vercel Firewall Traffic | One allowed request to /legal/subprocessors from 114.119.153.132 |
| During investigation | Terminal, VirusTotal, AbuseIPDB | DNS, network ownership, historical DNS and reputation checks |

The precise timestamp of the second HTTP request was not retained in the supplied Request Logs extract. The IP-filtered firewall views confirm that both addresses requested the same path, but the original Request IDs were not directly joined to the individual IP records.

## 4. Investigation Methodology and Findings

### 4.1 Vercel Firewall and Event Correlation

I filtered Firewall Traffic by each client IP for the same time window and compared the request paths, host, firewall actions, network provider and JA4 digest.

| Finding | 114.119.129.14 | 114.119.153.132 |
|---|---|---|
| Allowed requests in selected view | 1 | 1 |
| Request path | /legal/subprocessors | /legal/subprocessors |
| Host | www.rulepilot.app | www.rulepilot.app |
| ASN | AS136907 | AS136907 |
| Network provider | HUAWEI CLOUDS | HUAWEI CLOUDS |
| Reported IP country | Singapore | Singapore |
| Denied / rate-limited actions shown | None | None |

Both filtered views contain the same JA4 TLS fingerprint:

```text
t13d131100_f57a46bbacb6_ab7e3b40a677
```

This supports the hypothesis that the clients use similar TLS configurations. It does not uniquely identify a device or establish that both requests came from the same physical machine. Edge region alone would not have been sufficient to establish client location.

Evidence: [IP 114.119.129.14](../evidence/CASE-001/02-vercel-source-ip-129-14.png), [IP 114.119.153.132](../evidence/CASE-001/03-vercel-source-ip-153-132.png), [ASN details](../evidence/CASE-001/10-vercel-top-ips-asn.png), [IP-filtered query](../evidence/CASE-001/11-vercel-ip-filter-query.png).

### 4.2 Bot Attribution — Forward-Confirmed Reverse DNS (FCrDNS)

Since HTTP User-Agent strings can be spoofed, I performed reverse DNS lookups and then resolved each returned hostname back to an IP address.

```bash
nslookup 114.119.129.14
nslookup petalbot-114-119-129-14.petalsearch.com
nslookup 114.119.153.132
nslookup petalbot-114-119-153-132.petalsearch.com
```

| Original IP | Reverse DNS hostname | Forward DNS result |
|---|---|---|
| 114.119.129.14 | petalbot-114-119-129-14.petalsearch.com | 114.119.129.14 |
| 114.119.153.132 | petalbot-114-119-153-132.petalsearch.com | 114.119.153.132 |

Both forward lookups returned their respective original IP addresses. The matching DNS records, network ownership and claimed User-Agent provide strong evidence of association with PetalBot infrastructure. This does not guarantee that all traffic from these addresses is legitimate.

### 4.3 Threat Intelligence — VirusTotal

| Indicator | 114.119.129.14 | 114.119.153.132 |
|---|---|---|
| Malicious vendor verdicts | 0/92 | 0/92 |
| Other notable findings | 3 detected referring files | 1 Suspicious verdict (Gridinsoft) |
| Referring files | 8 | 4 |
| Age of last IP analysis at review | 19 days | 26 days |

For 114.119.129.14, two referring HTML files were flagged by 4 of 60 vendors each, and a TAR archive was flagged by 18 of 49. The five other referring files had zero malicious detections in their recorded analyses. For 114.119.153.132, the four referring files displayed zero malicious detections in their recorded analyses.

A referring file contains the IP address but does not, by itself, demonstrate communication with the address or malicious activity originating from it. I did not download or execute any files. Unrated vendors and outdated analyses also limit the meaning of a 0/92 result.

Passive DNS records for both IPs showed historical PetalBot-related hostnames from 2020 and 2021, supporting the current DNS findings. The records do not establish uninterrupted ownership.

Evidence: [VirusTotal vendor results](../evidence/CASE-001/06-virustotal-ip-153-132.png), [VirusTotal relations](../evidence/CASE-001/12-virustotal-relations-ip-153-132.png). Results for 114.119.129.14 were retained as textual observations rather than screenshots.

### 4.4 Threat Intelligence — AbuseIPDB

| Indicator | 114.119.129.14 | 114.119.153.132 |
|---|---|---|
| Abuse Confidence Score | 22% | 16% |
| ISP | Huawei-Cloud-SG | Huawei-Cloud-SG |
| Usage type | Data Center/Web Hosting/Transit | Data Center/Web Hosting/Transit |
| ASN | AS136907 | AS136907 |
| Historical reports | Not retained | 757 from 78 distinct reporters |
| Most recent report | Not retained | Approximately 3 weeks before review |

For 114.119.153.132, the visible recent report categories included Bad Web Bot (3) and Brute-Force (1). The site also indicated a downward activity trend.

These reports are relevant risk indicators, but the Abuse Confidence Score is not a measured probability of a future attack against RulePilot. Third-party reports were considered alongside the observed local behavior rather than used as the sole basis for blocking.

Evidence: [AbuseIPDB report](../evidence/CASE-001/09-abuseipdb-ip-153-132.png). The first IP's score was retained in text.

## 5. Risk Assessment and Classification

| Factor | Assessment |
|---|---|
| Accessed resource | Public legal page; no authentication expected |
| Request frequency | One allowed request per IP in the selected window |
| Attribution | Strongly consistent with PetalBot infrastructure |
| External reputation | Some adverse indicators; no malicious vendor verdicts in the reviewed IP scans |
| Attack behavior | None identified in the two scoped requests |
| Unauthorized disclosure | No evidence identified |
| Availability impact | No evidence identified |
| Final classification | Benign activity — no security incident identified |
| Severity | Low |

My initial suspicion of unauthorized resource discovery was revised after examining the public route, traffic pattern and corroborating attribution evidence. The available information did not justify an immediate block or incident escalation.

## 6. Recommendations

- Continue routine monitoring of bot traffic in Vercel.
- Reassess sources if their behavior changes, including unexpected request rates or attempts to access sensitive routes.
- Review WAF and rate-limiting policies according to the application's risk profile.
- Do not block an entire ASN or shared hosting network solely because of these observations.
- Preserve relevant request metadata and improve request-level correlation where possible, without logging credentials, tokens or personal data.

## 7. Limitations

- This assessment covers only the two PetalBot-related requests and the selected observation window; it is not a full security audit of RulePilot.
- Firewall aggregation linked each IP to the target path, but no direct Request ID-to-IP join was retained.
- The full User-Agent is truncated in the firewall screenshots; the PetalBot identity was assessed using the earlier Request Logs extract and DNS evidence.
- External reputation information is point-in-time, may contain inaccurate reports and may not reflect current activity.
- No packet captures, client-side telemetry or application response-body forensic examination were performed.
- Screenshots are portfolio copies. Two early Vercel screenshots were cropped and unrelated personal details/IP addresses were masked; the other five were converted to PNG. Original evidence was not modified.

## 8. Evidence Index

| ID | Evidence |
|---|---|
| E-02 | [Vercel source IP: 114.119.129.14](../evidence/CASE-001/02-vercel-source-ip-129-14.png) |
| E-03 | [Vercel source IP: 114.119.153.132](../evidence/CASE-001/03-vercel-source-ip-153-132.png) |
| E-06 | [VirusTotal detection results: 114.119.153.132](../evidence/CASE-001/06-virustotal-ip-153-132.png) |
| E-09 | [AbuseIPDB: 114.119.153.132](../evidence/CASE-001/09-abuseipdb-ip-153-132.png) |
| E-10 | [Vercel Top IPs and ASN information](../evidence/CASE-001/10-vercel-top-ips-asn.png) |
| E-11 | [Vercel IP-filtered query](../evidence/CASE-001/11-vercel-ip-filter-query.png) |
| E-12 | [VirusTotal Relations: 114.119.153.132](../evidence/CASE-001/12-virustotal-relations-ip-153-132.png) |

The non-consecutive evidence IDs preserve the original collection plan. Request Logs, terminal DNS results and some reputation results are summarized as textual observations above; no screenshots are claimed for them.

## 9. Lessons Learned

This investigation reinforced the importance of separating client attribution, threat intelligence and actual observed behavior. An unfamiliar route or an IP with a negative reputation does not automatically establish an incident. Effective SOC triage requires corroborating evidence, an assessment of impact, proportionate action and clear documentation of uncertainty.

## References

- [Vercel Firewall Observability](https://vercel.com/docs/vercel-firewall/firewall-observability)
- [Vercel Firewall Concepts — TLS fingerprinting](https://vercel.com/docs/vercel-firewall/firewall-concepts)
- [VirusTotal IP address relationships](https://docs.virustotal.com/reference/ip-object)
- [VirusTotal — 114.119.129.14](https://www.virustotal.com/gui/ip-address/114.119.129.14)
- [VirusTotal — 114.119.153.132](https://www.virustotal.com/gui/ip-address/114.119.153.132)
- [AbuseIPDB — 114.119.129.14](https://www.abuseipdb.com/check/114.119.129.14)
- [AbuseIPDB — 114.119.153.132](https://www.abuseipdb.com/check/114.119.153.132)

---

This case documents a defensive investigation of traffic observed on my own application. It contains no production credentials, customer records or independent claims of malicious conduct by the identified network operator.
