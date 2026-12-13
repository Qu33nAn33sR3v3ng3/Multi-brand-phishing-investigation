# Investigation of a Suspected Multi-Brand Phishing Infrastructure Cluster: Amazon Product Recall Vishing Campaign

**CTI-2026-001 | 11 December 2026 | Sanitised public edition**

I investigated a suspicious Amazon recall voicemail by checking its linked domain against DNS and VirusTotal records. The evidence pointed to brand impersonation, but I couldn’t verify who sent the voicemail, whether the related domains shared an operator, or whether anyone was compromised.

[Read the full investigation (PDF)](CTI-2026-001.pdf)

## Executive assessment

An unsolicited voicemail impersonating Amazon’s safety team directed the recipient to amzqnb[.]com to arrange a refund for an unspecified recalled product. The domain was registered on 1 December 2026 and resolved to 43.172.5.80 on 11 December. VirusTotal historical records associate that address with multiple brand-themed domains, several flagged by security vendors.
Assessment: high confidence that the voicemail is a fraudulent impersonation attempt; moderate confidence that the associated domains represent a coordinated phishing infrastructure cluster. Credential theft, malware delivery and successful compromise are not established.

## 01 / Scope and methodology

The investigator collected WHOIS and DNS output in Kali Linux, reviewed existing VirusTotal URL and IP reports, and supplied a voicemail transcript. An initial Nmap scan targeted 23.60.139.209; its output was not supplied. Subsequent analysis focused on passive intelligence rather than further active scanning. This report is a portfolio case study, not an independently verified forensic examination.

## 02 / Social engineering

The caller claimed a previously purchased item was subject to a recall, cited an order reference (redacted), instructed the recipient to stop using the item and promised a full refund. The message did not identify the product. The order reference had a nonstandard grouping compared with the typical Amazon order format. The combination of safety concerns, urgency, corporate authority and financial incentive supports the impersonation assessment. The requested destination was not an Amazon domain. The actual objective remains unknown.

## 03 / Domain and infrastructure

Domain WHOIS: created 2026-12-01 16:28:01 UTC; expires 2027-12-01; registrar Dominet (HK) Limited, IANA 3775; nameservers NS7.ALIDNS.COM and NS8.ALIDNS.COM; DNSSEC unsigned. Registrar abuse mailbox: domainabuse@service.aliyun.com.
DNS on 11 December: A record 43.172.5.80; no values returned for AAAA, CNAME, MX or TXT using dig +short. Empty output does not distinguish all DNS failure or absence conditions.
APNIC WHOIS: ACEVILLE PTE. LTD., registered country Singapore; allocation 43.160.0.0–43.175.255.255; route object 43.172.5.0/24, origin AS132203. Tencent contact information appears in the record. The abuse mailbox abuse@tencent.com is marked invalid; use an official reporting channel instead. Registration country does not establish server location or actor nationality.

## 04 / Redirect and HTTP evidence

VirusTotal URL report, 9 December: 1/93 malicious detections; Webroot classified the URL as phishing and other frauds, while Fortinet and alphaMountain.ai labelled it spam. The recorded chain was HTTP domain root → HTTPS domain root → HTTPS domain path /iaZpvBhB → legitimate Apple homepage. Final response: HTTP 200, server header Apple, 252.69 KB body, Apple homepage metadata. The final serving IP was 23.60.139.209; it is not evidence of attacker-controlled infrastructure.
Separate IP-based URL reports on 4 December showed HTTP 200 (615 bytes), HTTPS 404, and 4/93 detections for each URL. The HTTP server header advertised nginx/1.24.0 (Ubuntu). A default page is plausible but not confirmed. Headers are not proof of the underlying operating system. Redirect cloaking or campaign inactivity remains hypothetical.

| Indicator | Role / assessment |
| --- | --- |
| amzqnb[.]com | Primary suspected phishing domain |
| 43.172.5.80 | Associated IP; suspicious, not proven dedicated |
| /iaZpvBhB | Observed intermediate path; purpose unknown |
| 23.60.139.209 | Final Apple-serving IP; exclude from malicious IOC list |

## 05 / Historical correlation

VirusTotal displayed 82 passive DNS associations for 43.172.5.80. Seven of the ten visible entries had detections. Brand-themed names suggest possible impersonation of delivery services, motor vehicle agencies and Amazon. Five historical TLS certificate subjects were shown, with first-seen dates from 8 October to 1 December. These records support infrastructure reuse, but do not establish common ownership or continuous malicious operation.

| Domain | Date resolved | Detections |
| --- | --- | --- |
| dmvxk[.]com | Dec 10 | 0/92 |
| fedexmnb[.]com | Dec 5 | 5/92 |
| dmvxy[.]com | Dec 4 | 0/92 |
| amzqnb[.]com | Dec 1 | 1/92 |
| fedexknb[.]com | Nov 30 | 3/92 |
| dmvxh[.]com | Nov 28 | 11/92 |
| dmvxw[.]com | Nov 25 | 6/92 |
| dmvxu[.]com | Nov 25 | 0/92 |
| dmvxq[.]com | Nov 24 | 1/92 |
| fedexjnb[.]com | Nov 24 | 1/92 |

| Certificate subject | First seen (2026) |
| --- | --- |
| amzqnb[.]com | Dec 1 |
| dmbrnb[.]com | Nov 20 |
| fedexab[.]com | Oct 24 |
| fedexbl[.]com | Oct 21 |
| fedexcd[.]com | Oct 8 |

## 06 / Timeline (UTC)

2026-10-08 — Earliest visible historical certificate association (FedEx-themed domain).
2026-10-13 — First submission of the IP-based URL to VirusTotal.
2026-12-01 — Domain registration; passive DNS and certificate association observed.
2026-12-02 — First domain URL submission at 17:16:51, about 25 hours after registration.
2026-12-04 — IP-based URL analysis records HTTP/HTTPS detections.
2026-12-09 — Domain URL analysis records redirect to Apple.
2026-12-11 — Investigator obtains DNS and WHOIS evidence. Voicemail receipt time not supplied.

## 07 / ATT&CK mapping and confidence

T1566.004 — Spearphishing Voice: plausible mapping for the unsolicited voice lure; no enterprise initial access established.
T1656 — Impersonation: strongly supported by the claimed Amazon identity.
T1583.001 — Acquire Infrastructure: Domains: plausible; actor acquisition not directly observed.
T1583.003 — Acquire Infrastructure: Virtual Private Server: low confidence; hosting model not verified.
These mappings are analytical labels, not confirmed adversary actions.

## 08 / Response and limitations

Preserve the original voicemail, timestamps, screenshots and terminal output privately. Verify any recall through the official Amazon app or account, not the supplied link. Report the domain to its registrar and the impersonation to Amazon, the FTC or IC3. Avoid visiting related domains or conducting further unauthorised scans. If credentials or payment details were submitted, contact the relevant provider promptly.
No direct malicious page, credential collection, payload, victim compromise or actor identity was established. Shared hosting and changing IP assignments remain alternative explanations. Detection ratios are snapshots, not probabilities. The report uses only supplied evidence; no independent live verification was performed. The order reference and local terminal identity are omitted for public release.

## 09 / Evidence register

E01 — User-supplied voicemail transcript (receipt date unknown; order reference redacted).
E02 — VirusTotal domain URL Detection and Details screenshots, analysis 9 Dec 2026 (four screenshots).
E03 — Domain WHOIS and DNS terminal output, 11 Dec 2026.
E04 — APNIC IP WHOIS terminal output, 11 Dec 2026.
E05 — VirusTotal IP-based URL History, HTTP Response and Network Requests screenshots, analysis 4 Dec 2026 (two screenshots).
E06 — VirusTotal IP Relations screenshots showing passive DNS and historical TLS certificates (two screenshots).
Raw evidence should be retained privately; this public report reproduces selected observations in text and defangs suspicious domains.
