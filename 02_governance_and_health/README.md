# 2. Governance, Audit, REST API & Platform Health

## 2.1 Change Auditing, Capabilities & Search Activity — A. Audit Dashboard and Alert Edits

Tracks all granted edit operations in _audit and classifies them into Saved Searches/Alerts vs. Dashboards.

- File: [`18_a_audit_dashboard_and_alert_edits.spl`](./18_a_audit_dashboard_and_alert_edits.spl)

## 2.1 Change Auditing, Capabilities & Search Activity — B. Monitor | delete Capability and Ad-Hoc Execution

Identifies users holding the delete_by_keyword capability and audits actual | delete command executions.

- File: [`19_b_monitor_delete_capability_and_ad_hoc_execution.spl`](./19_b_monitor_delete_capability_and_ad_hoc_execution.spl)

## 2.1 Change Auditing, Capabilities & Search Activity — B. Monitor | delete Capability and Ad-Hoc Execution

Identifies users holding the delete_by_keyword capability and audits actual | delete command executions.

- File: [`20_b_monitor_delete_capability_and_ad_hoc_execution_2.spl`](./20_b_monitor_delete_capability_and_ad_hoc_execution_2.spl)

## 2.1 Change Auditing, Capabilities & Search Activity — C. Extract Full Nested search= String from _audit

Uses a greedy match (.*) anchored by , incomplete_bucket_maps= to prevent premature truncation when the audited SPL contains nested search= clauses.

- File: [`21_c_extract_full_nested_search_string_from_audit.spl`](./21_c_extract_full_nested_search_string_from_audit.spl)

## 2.1 Change Auditing, Capabilities & Search Activity — D. Search History Audit (User, Index, Sourcetype & Latest Run)

Lists who ran which search, the target index and sourcetype, and when it was last executed.

- File: [`22_d_search_history_audit_user_index_sourcetype_lates.spl`](./22_d_search_history_audit_user_index_sourcetype_lates.spl)

## 2.1 Change Auditing, Capabilities & Search Activity — E. Average Search Duration by Host (timechart) & Detailed User Activity

Tracks 15-minute average search runtimes per host and classifies user searches as scheduled, summary, or ad-hoc.

- File: [`23_e_average_search_duration_by_host_timechart_detail.spl`](./23_e_average_search_duration_by_host_timechart_detail.spl)

## 2.1 Change Auditing, Capabilities & Search Activity — E. Average Search Duration by Host (timechart) & Detailed User Activity

Tracks 15-minute average search runtimes per host and classifies user searches as scheduled, summary, or ad-hoc.

- File: [`24_e_average_search_duration_by_host_timechart_detail_2.spl`](./24_e_average_search_duration_by_host_timechart_detail_2.spl)

## 2.2 Asset, Lookup & Index Inventory — A. Find All References to a Specific CSV Lookup

Searches all saved searches, alerts, and dashboards to map dependencies on a target CSV lookup before modifying or removing it.

- File: [`25_a_find_all_references_to_a_specific_csv_lookup.spl`](./25_a_find_all_references_to_a_specific_csv_lookup.spl)

## 2.2 Asset, Lookup & Index Inventory — B. Classify Saved Search Lookup Usage (Read vs. Write)

Inventories all lookups referenced by saved searches and distinguishes read operations (lookup/inputlookup) from write operations (outputlookup).

- File: [`26_b_classify_saved_search_lookup_usage_read_vs_write.spl`](./26_b_classify_saved_search_lookup_usage_read_vs_write.spl)

## 2.2 Asset, Lookup & Index Inventory — C. Inventory All Referenced Indexes Across Knowledge Objects

Extracts all non-internal (_*) indexes referenced in saved searches, alerts, and dashboards.

- File: [`27_c_inventory_all_referenced_indexes_across_knowledg.spl`](./27_c_inventory_all_referenced_indexes_across_knowledg.spl)

## 2.3 Sourcetype Validation, Retention, SLA & Licensing — A. Index Health Report: Retention, Size & Fill Percentage (rest /services/data/indexes)
- File: [`28_a_index_health_report_retention_size_fill_percenta.spl`](./28_a_index_health_report_retention_size_fill_percenta.spl)

## 2.3 Sourcetype Validation, Retention, SLA & Licensing — B. dbinspect Retention Verification (Alert When Actual Range < frozenYears)

Joins dbinspect earliest/latest bucket timestamps with indexes.conf REST metadata to flag indexes whose actual data span is shorter than their configured retention.

- File: [`29_b_dbinspect_retention_verification_alert_when_actu.spl`](./29_b_dbinspect_retention_verification_alert_when_actu.spl)

## 2.3 Sourcetype Validation, Retention, SLA & Licensing — C. Indexing Delay & Event Truncation Assessment (Dashboard 004)

Tracks perc99.9 indexing delay and inspects maximum raw event size (len(_raw)) to spot events approaching TRUNCATE limits.

- File: [`30_c_indexing_delay_event_truncation_assessment_dashb.spl`](./30_c_indexing_delay_event_truncation_assessment_dashb.spl)

## 2.3 Sourcetype Validation, Retention, SLA & Licensing — C. Indexing Delay & Event Truncation Assessment (Dashboard 004)

Tracks perc99.9 indexing delay and inspects maximum raw event size (len(_raw)) to spot events approaching TRUNCATE limits.

- File: [`31_c_indexing_delay_event_truncation_assessment_dashb_2.spl`](./31_c_indexing_delay_event_truncation_assessment_dashb_2.spl)

## 2.3 Sourcetype Validation, Retention, SLA & Licensing — D. Field Coverage Summary & Data Type Profiling (fieldsummary)

Profiles up to 100,000 events, returning field coverage percentage and inferred data type (Number vs. String).

- File: [`32_d_field_coverage_summary_data_type_profiling_field.spl`](./32_d_field_coverage_summary_data_type_profiling_field.spl)

## 2.3 Sourcetype Validation, Retention, SLA & Licensing — E. 14-Day vs. Prior 14-Day Sourcetype Volume Drop Detection

Compares daily median event counts from the last 14 days against the preceding 14-day baseline to detect silently failing sourcetypes.

- File: [`33_e_14_day_vs_prior_14_day_sourcetype_volume_drop_de.spl`](./33_e_14_day_vs_prior_14_day_sourcetype_volume_drop_de.spl)

## 2.3 Sourcetype Validation, Retention, SLA & Licensing — F. Missing/Stale Sourcetype SLA Alert & Daily Data Loss Timechart

Compares each sourcetype's latest event timestamp against its expected reporting SLA lookup, and charts daily volume per sourcetype.

- File: [`34_f_missing_stale_sourcetype_sla_alert_daily_data_lo.spl`](./34_f_missing_stale_sourcetype_sla_alert_daily_data_lo.spl)

## 2.3 Sourcetype Validation, Retention, SLA & Licensing — F. Missing/Stale Sourcetype SLA Alert & Daily Data Loss Timechart

Compares each sourcetype's latest event timestamp against its expected reporting SLA lookup, and charts daily volume per sourcetype.

- File: [`35_f_missing_stale_sourcetype_sla_alert_daily_data_lo_2.spl`](./35_f_missing_stale_sourcetype_sla_alert_daily_data_lo_2.spl)

## 2.3 Sourcetype Validation, Retention, SLA & Licensing — G. Indexer & Forwarder License Usage Breakdown (license_usage.log)

Tracks 7-day daily GB indexed per indexer and 24-hour GB volume per forwarder (h) and source/sourcetype (idx, s, st).

- File: [`36_g_indexer_forwarder_license_usage_breakdown_licens.spl`](./36_g_indexer_forwarder_license_usage_breakdown_licens.spl)

## 2.3 Sourcetype Validation, Retention, SLA & Licensing — G. Indexer & Forwarder License Usage Breakdown (license_usage.log)

Tracks 7-day daily GB indexed per indexer and 24-hour GB volume per forwarder (h) and source/sourcetype (idx, s, st).

- File: [`37_g_indexer_forwarder_license_usage_breakdown_licens_2.spl`](./37_g_indexer_forwarder_license_usage_breakdown_licens_2.spl)
