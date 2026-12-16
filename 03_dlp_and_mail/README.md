# 3. DLP, Mail Relay & Dynamic Alerting

## 3.1 Mail Relay vs. Forcepoint Missing Alert Check — 3.1 Mail Relay vs. Forcepoint Missing Alert Check

Performs a left join between mailrelay traffic and forcepoint events to flag emails missing a corresponding Syslog alert.

- File: [`38_3_1_mail_relay_vs_forcepoint_missing_alert_check_3_3.spl`](./38_3_1_mail_relay_vs_forcepoint_missing_alert_check_3_3.spl)

## 3.2 DLP Incident SLA Breach During Business Hours (>2h Untreated) — 3.2 DLP Incident SLA Breach During Business Hours (>2h Untreated)

Correlates release alerts in exchange with remediation logs in point and exclusions in glass, flagging untreated incidents older than 2 hours during Sun–Thu 08:00–18:00.

- File: [`39_3_2_dlp_incident_sla_breach_during_business_hours__4.spl`](./39_3_2_dlp_incident_sla_breach_during_business_hours__4.spl)

## 3.3 SOAR/Phantom Security Alert Volume & Resolution Time — 3.3 SOAR/Phantom Security Alert Volume & Resolution Time

Deduplicates Phantom alerts by id, computes resolution duration in minutes (TimeDiffInMinute), and aggregates total alerts by rule name.

- File: [`40_3_3_soar_phantom_security_alert_volume_resolution__5.spl`](./40_3_3_soar_phantom_security_alert_volume_resolution__5.spl)

## 3.4 Week-over-Week Recurring Blacklisted Recipients — 3.4 Week-over-Week Recurring Blacklisted Recipients

Detects external recipients matching Blacklist.csv across consecutive weeks using streamstats.

- File: [`41_3_4_week_over_week_recurring_blacklisted_recipient_6.spl`](./41_3_4_week_over_week_recurring_blacklisted_recipient_6.spl)

## 3.5 Dynamic HTML Email Alerting & Random Alert ID (sendresults) — 3.5 Dynamic HTML Email Alerting & Random Alert ID (sendresults)

Builds a styled HTML alert body with conditional row highlighting (alert), dynamic recipient routing, and a generated 6-digit alert_id.

- File: [`42_3_5_dynamic_html_email_alerting_random_alert_id_se_7.spl`](./42_3_5_dynamic_html_email_alerting_random_alert_id_se_7.spl)
