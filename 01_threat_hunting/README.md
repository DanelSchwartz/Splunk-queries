# 1. Threat Hunting & Security Detection

## 1.1 Investigating Abnormal Blue Coat Log Volume Spikes — A. 7-Day Baseline Comparison (Median & p95)

Detects sharp volume spikes (e.g., 4M to 300M events/day) at the host and source level using fast tstats aggregation.

- File: [`01_1_1_investigating_abnormal_blue_coat_log_volume_sp.spl`](./01_1_1_investigating_abnormal_blue_coat_log_volume_sp.spl)

## 1.1 Investigating Abnormal Blue Coat Log Volume Spikes — B. Duplicate Raw/Logical Event Detection

Checks whether a volume spike is caused by duplicate log ingestion from the same host or multiple sources using md5(_raw).

- File: [`02_1_1_investigating_abnormal_blue_coat_log_volume_sp.spl`](./02_1_1_investigating_abnormal_blue_coat_log_volume_sp.spl)

## 1.1 Investigating Abnormal Blue Coat Log Volume Spikes — C. Index-to-Event Lag and Field Fill-Rate Degradation

Measures ingestion lag (_indextime - _time) and monitors whether key extracted fields stop populating.

- File: [`03_1_1_investigating_abnormal_blue_coat_log_volume_sp.spl`](./03_1_1_investigating_abnormal_blue_coat_log_volume_sp.spl)

## 1.1 Investigating Abnormal Blue Coat Log Volume Spikes — D. Private IP Subnet Aggregation (/24 and /16)

Aggregates internal Blue Coat source IPs to identify which subnets generate the highest number of unique client addresses.

- File: [`04_1_1_investigating_abnormal_blue_coat_log_volume_sp.spl`](./04_1_1_investigating_abnormal_blue_coat_log_volume_sp.spl)

## 1.2 DNS Tunneling Detection (datamodel=Network_Resolution.DNS) — A. Excessively Long DNS Queries

Flags DNS queries exceeding 100 characters—a classic indicator of encoded data exfiltration inside subdomains.

- File: [`05_1_2_dns_tunneling_detection_datamodel_network_reso.spl`](./05_1_2_dns_tunneling_detection_datamodel_network_reso.spl)

## 1.2 DNS Tunneling Detection (datamodel=Network_Resolution.DNS) — B. Client DNS Burst Detection via Z-Score

Calculates the mean and standard deviation per endpoint across 30-second windows and flags statistical bursts (zscore > 3).

- File: [`06_1_2_dns_tunneling_detection_datamodel_network_reso.spl`](./06_1_2_dns_tunneling_detection_datamodel_network_reso.spl)

## 1.2 DNS Tunneling Detection (datamodel=Network_Resolution.DNS) — C. Subdomain Entropy, Label Length, and Rare Record Types (TXT/NULL)

Combines high Shannon entropy and long subdomain labels with rare TXT or NULL record types commonly used in C2 channels.

- File: [`07_1_2_dns_tunneling_detection_datamodel_network_reso.spl`](./07_1_2_dns_tunneling_detection_datamodel_network_reso.spl)

## 1.3 DNS Beaconing, Suspicious Domains, and Unauthorized DNS Servers — A. DNS Beaconing via Interval Variance

Computes the time gap between consecutive queries to the same domain and flags periodic beaconing with low variance (VarianceBeaconTime < 60).

- File: [`08_1_3_dns_beaconing_suspicious_domains_and_unauthori.spl`](./08_1_3_dns_beaconing_suspicious_domains_and_unauthori.spl)

## 1.3 DNS Beaconing, Suspicious Domains, and Unauthorized DNS Servers — B. Suspicious Base64-Encoded DNS Subdomains

Filters DNS responses and TXT queries for long domains containing digits and Base64-encoded subdomain prefixes.

- File: [`09_1_3_dns_beaconing_suspicious_domains_and_unauthori.spl`](./09_1_3_dns_beaconing_suspicious_domains_and_unauthori.spl)

## 1.3 DNS Beaconing, Suspicious Domains, and Unauthorized DNS Servers — C. Unauthorized External/Internal DNS Servers

Compares observed DNS destination IPs against an allowlist lookup of authorized DNS servers.

- File: [`10_1_3_dns_beaconing_suspicious_domains_and_unauthori.spl`](./10_1_3_dns_beaconing_suspicious_domains_and_unauthori.spl)

## 1.4 Windows, Kerberos, Brute Force & Punycode Monitoring — A. Remote Access to Windows Admin Shares (RDP + Share Access)

Correlates RDP logons (EventCode=1149, 4624 Logon Type 7/10) with administrative share access (EventCode=5140 for C$, Admin$, etc.) by Account_Name and Logon_ID.

- File: [`11_1_4_windows_kerberos_brute_force_punycode_monitori.spl`](./11_1_4_windows_kerberos_brute_force_punycode_monitori.spl)

## 1.4 Windows, Kerberos, Brute Force & Punycode Monitoring — B. Possible Golden Ticket Usage (Kerberos Anomalies)

Detects anomalous Kerberos ticket encryption types and flags (4768, 4769) correlated with special privileges (4672) and network/RDP logons (4624).

- File: [`12_1_4_windows_kerberos_brute_force_punycode_monitori.spl`](./12_1_4_windows_kerberos_brute_force_punycode_monitori.spl)

## 1.4 Windows, Kerberos, Brute Force & Punycode Monitoring — C. Failed Authentication to Non-Existing Accounts

Identifies account enumeration or brute-force attempts targeting non-existent accounts (Sub_Status=0xC0000064).

- File: [`13_1_4_windows_kerberos_brute_force_punycode_monitori.spl`](./13_1_4_windows_kerberos_brute_force_punycode_monitori.spl)

## 1.4 Windows, Kerberos, Brute Force & Punycode Monitoring — D. Common Suspicious Windows Security EventCodes Overview

Categorizes high-signal Windows Security EventIDs (audit log tampering, account modification, password changes, privilege escalation, logons) with sparklines.

- File: [`14_1_4_windows_kerberos_brute_force_punycode_monitori.spl`](./14_1_4_windows_kerberos_brute_force_punycode_monitori.spl)

## 1.4 Windows, Kerberos, Brute Force & Punycode Monitoring — E. Brute Force: 5 Failed Logins Followed by Successful Login

Uses a sliding streamstats window=6 per user_ip and user_name to detect 5 failed attempts immediately followed by a successful login.

- File: [`15_1_4_windows_kerberos_brute_force_punycode_monitori.spl`](./15_1_4_windows_kerberos_brute_force_punycode_monitori.spl)

## 1.4 Windows, Kerberos, Brute Force & Punycode Monitoring — F. Accidental Password Typed in Username Field (WinEventLog:Security)

Detects failed Windows logons where the captured User_Name matches password complexity rules (>=10 chars, upper, lower, digit, special char).

- File: [`16_1_4_windows_kerberos_brute_force_punycode_monitori.spl`](./16_1_4_windows_kerberos_brute_force_punycode_monitori.spl)

## 1.4 Windows, Kerberos, Brute Force & Punycode Monitoring — G. Punycode Domain Detection (^xn--)

Flags recipient email domains using Punycode encoding, commonly seen in homograph phishing attacks.

- File: [`17_1_4_windows_kerberos_brute_force_punycode_monitori.spl`](./17_1_4_windows_kerberos_brute_force_punycode_monitori.spl)
