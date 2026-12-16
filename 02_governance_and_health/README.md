# 2. Governance, Audit, REST API & Platform Health

## 2.1 Change Auditing, Capabilities & Search Activity — A. Audit Dashboard and Alert Edits

Tracks all granted edit operations in _audit and classifies them into Saved Searches/Alerts vs. Dashboards.

- File: [`18_2_1_change_auditing_capabilities_search_activity_a.spl`](./18_2_1_change_auditing_capabilities_search_activity_a.spl)

## 2.1 Change Auditing, Capabilities & Search Activity — B. Monitor | delete Capability and Ad-Hoc Execution

Identifies users holding the delete_by_keyword capability and audits actual | delete command executions.

- File: [`19_2_1_change_auditing_capabilities_search_activity_b.spl`](./19_2_1_change_auditing_capabilities_search_activity_b.spl)

## 2.1 Change Auditing, Capabilities & Search Activity — B. Monitor | delete Capability and Ad-Hoc Execution

Identifies users holding the delete_by_keyword capability and audits actual | delete command executions.

- File: [`20_2_1_change_auditing_capabilities_search_activity_b_2.spl`](./20_2_1_change_auditing_capabilities_search_activity_b_2.spl)

## 2.1 Change Auditing, Capabilities & Search Activity — C. Extract Full Nested search= String from _audit

Uses a greedy match (.*) anchored by , incomplete_bucket_maps= to prevent premature truncation when the audited SPL contains nested search= clauses.

- File: [`21_2_1_change_auditing_capabilities_search_activity_c.spl`](./21_2_1_change_auditing_capabilities_search_activity_c.spl)

## 2.1 Change Auditing, Capabilities & Search Activity — D. Search History Audit (User, Index, Sourcetype & Latest Run)

Lists who ran which search, the target index and sourcetype, and when it was last executed.

- File: [`22_2_1_change_auditing_capabilities_search_activity_d.spl`](./22_2_1_change_auditing_capabilities_search_activity_d.spl)

## 2.1 Change Auditing, Capabilities & Search Activity — E. Average Search Duration by Host (timechart) & Detailed User Activity

Tracks 15-minute average search runtimes per host and classifies user searches as scheduled, summary, or ad-hoc.

- File: [`23_2_1_change_auditing_capabilities_search_activity_e.spl`](./23_2_1_change_auditing_capabilities_search_activity_e.spl)

## 2.1 Change Auditing, Capabilities & Search Activity — E. Average Search Duration by Host (timechart) & Detailed User Activity

Tracks 15-minute average search runtimes per host and classifies user searches as scheduled, summary, or ad-hoc.

- File: [`24_2_1_change_auditing_capabilities_search_activity_e_2.spl`](./24_2_1_change_auditing_capabilities_search_activity_e_2.spl)

## 2.2 Asset, Lookup & Index Inventory — A. Find All References to a Specific CSV Lookup

Searches all saved searches, alerts, and dashboards to map dependencies on a target CSV lookup before modifying or removing it.

- File: [`25_2_2_asset_lookup_index_inventory_a_find_all_refere.spl`](./25_2_2_asset_lookup_index_inventory_a_find_all_refere.spl)

## 2.2 Asset, Lookup & Index Inventory — B. Classify Saved Search Lookup Usage (Read vs. Write)

Inventories all lookups referenced by saved searches and distinguishes read operations (lookup/inputlookup) from write operations (outputlookup).

- File: [`26_2_2_asset_lookup_index_inventory_b_classify_saved_.spl`](./26_2_2_asset_lookup_index_inventory_b_classify_saved_.spl)

## 2.2 Asset, Lookup & Index Inventory — C. Inventory All Referenced Indexes Across Knowledge Objects

Extracts all non-internal (_*) indexes referenced in saved searches, alerts, and dashboards.

- File: [`27_2_2_asset_lookup_index_inventory_c_inventory_all_r.spl`](./27_2_2_asset_lookup_index_inventory_c_inventory_all_r.spl)

## 2.3 Sourcetype Validation, Retention, SLA & Licensing — A. Index Health Report: Retention, Size & Fill Percentage (rest /services/data/indexes)
- File: [`28_2_3_sourcetype_validation_retention_sla_licensing_.spl`](./28_2_3_sourcetype_validation_retention_sla_licensing_.spl)

## 2.3 Sourcetype Validation, Retention, SLA & Licensing — B. dbinspect Retention Verification (Alert When Actual Range < frozenYears)

Joins dbinspect earliest/latest bucket timestamps with indexes.conf REST metadata to flag indexes whose actual data span is shorter than their configured retention.

- File: [`29_2_3_sourcetype_validation_retention_sla_licensing_.spl`](./29_2_3_sourcetype_validation_retention_sla_licensing_.spl)

## 2.3 Sourcetype Validation, Retention, SLA & Licensing — C. Indexing Delay & Event Truncation Assessment (Dashboard 004)

Tracks perc99.9 indexing delay and inspects maximum raw event size (len(_raw)) to spot events approaching TRUNCATE limits.

- File: [`30_2_3_sourcetype_validation_retention_sla_licensing_.spl`](./30_2_3_sourcetype_validation_retention_sla_licensing_.spl)

## 2.3 Sourcetype Validation, Retention, SLA & Licensing — C. Indexing Delay & Event Truncation Assessment (Dashboard 004)

Tracks perc99.9 indexing delay and inspects maximum raw event size (len(_raw)) to spot events approaching TRUNCATE limits.

- File: [`31_2_3_sourcetype_validation_retention_sla_licensing__2.spl`](./31_2_3_sourcetype_validation_retention_sla_licensing__2.spl)

## 2.3 Sourcetype Validation, Retention, SLA & Licensing — D. Field Coverage Summary & Data Type Profiling (fieldsummary)

Profiles up to 100,000 events, returning field coverage percentage and inferred data type (Number vs. String).

- File: [`32_2_3_sourcetype_validation_retention_sla_licensing_.spl`](./32_2_3_sourcetype_validation_retention_sla_licensing_.spl)

## 2.3 Sourcetype Validation, Retention, SLA & Licensing — E. 14-Day vs. Prior 14-Day Sourcetype Volume Drop Detection

Compares daily median event counts from the last 14 days against the preceding 14-day baseline to detect silently failing sourcetypes.

- File: [`33_2_3_sourcetype_validation_retention_sla_licensing_.spl`](./33_2_3_sourcetype_validation_retention_sla_licensing_.spl)

## 2.3 Sourcetype Validation, Retention, SLA & Licensing — F. Missing/Stale Sourcetype SLA Alert & Daily Data Loss Timechart

Compares each sourcetype's latest event timestamp against its expected reporting SLA lookup, and charts daily volume per sourcetype.

- File: [`34_2_3_sourcetype_validation_retention_sla_licensing_.spl`](./34_2_3_sourcetype_validation_retention_sla_licensing_.spl)

## 2.3 Sourcetype Validation, Retention, SLA & Licensing — F. Missing/Stale Sourcetype SLA Alert & Daily Data Loss Timechart

Compares each sourcetype's latest event timestamp against its expected reporting SLA lookup, and charts daily volume per sourcetype.

- File: [`35_2_3_sourcetype_validation_retention_sla_licensing__2.spl`](./35_2_3_sourcetype_validation_retention_sla_licensing__2.spl)

## 2.3 Sourcetype Validation, Retention, SLA & Licensing — G. Indexer & Forwarder License Usage Breakdown (license_usage.log)

Tracks 7-day daily GB indexed per indexer and 24-hour GB volume per forwarder (h) and source/sourcetype (idx, s, st).

- File: [`36_2_3_sourcetype_validation_retention_sla_licensing_.spl`](./36_2_3_sourcetype_validation_retention_sla_licensing_.spl)

## 2.3 Sourcetype Validation, Retention, SLA & Licensing — G. Indexer & Forwarder License Usage Breakdown (license_usage.log)

Tracks 7-day daily GB indexed per indexer and 24-hour GB volume per forwarder (h) and source/sourcetype (idx, s, st).

- File: [`37_2_3_sourcetype_validation_retention_sla_licensing__2.spl`](./37_2_3_sourcetype_validation_retention_sla_licensing__2.spl)
