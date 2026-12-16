# 4. Data Wrangling & Advanced SPL Techniques

## 4.1 Gmail/Googlemail Canonicalization & Watchlist Matching — 4.1 Gmail/Googlemail Canonicalization & Watchlist Matching

Strips +alias suffixes, normalizes googlemail.com to gmail.com, and removes local-part dots (dot-trick) before matching against watched_emails.

- File: [`43_4_1_gmail_googlemail_canonicalization_watchlist_ma_8.spl`](./43_4_1_gmail_googlemail_canonicalization_watchlist_ma_8.spl)

## 4.2 Decode HTML Entities to Unicode (Pure SPL mvmap & Lookup) — 4.2 Decode HTML Entities to Unicode (Pure SPL mvmap & Lookup)

Converts decimal (&#1040;) and hex (&#x...;) HTML entities directly into Unicode characters using mvmap + printf("%c", ...) without needing an external lookup.

- File: [`44_4_2_decode_html_entities_to_unicode_pure_spl_mvmap_9.spl`](./44_4_2_decode_html_entities_to_unicode_pure_spl_mvmap_9.spl)

## 4.2 Decode HTML Entities to Unicode (Pure SPL mvmap & Lookup) — 4.2 Decode HTML Entities to Unicode (Pure SPL mvmap & Lookup)

Converts decimal (&#1040;) and hex (&#x...;) HTML entities directly into Unicode characters using mvmap + printf("%c", ...) without needing an external lookup.

- File: [`45_4_2_decode_html_entities_to_unicode_pure_spl_mvmap_10.spl`](./45_4_2_decode_html_entities_to_unicode_pure_spl_mvmap_10.spl)

## 4.3 Host-by-Day Matrix (xyseries) — 4.3 Host-by-Day Matrix (xyseries)

Pivots daily metrics into a two-dimensional matrix with dates as rows and hosts as columns.

- File: [`46_4_3_host_by_day_matrix_xyseries_4_3_host_by_day_ma_11.spl`](./46_4_3_host_by_day_matrix_xyseries_4_3_host_by_day_ma_11.spl)

## 4.4 Value Transitions & Repeated Change Detection (streamstats & mvjoin) — A. Combine Multi-Row Field Values and Track Transitions
- File: [`47_4_4_value_transitions_repeated_change_detection_st.spl`](./47_4_4_value_transitions_repeated_change_detection_st.spl)

## 4.4 Value Transitions & Repeated Change Detection (streamstats & mvjoin) — B. Detect Repeated Identifier Changes Over 90 Days (dc(ID_VALUE) > 7)
- File: [`48_4_4_value_transitions_repeated_change_detection_st.spl`](./48_4_4_value_transitions_repeated_change_detection_st.spl)

## 4.5 Dynamic Thresholds, Off-Hours Filtering & Hourly Comparisons — A. Day-of-Month Dynamic Thresholds (Days 10–15: 700, Other Days: 300)
- File: [`49_4_5_dynamic_thresholds_off_hours_filtering_hourly_.spl`](./49_4_5_dynamic_thresholds_off_hours_filtering_hourly_.spl)

## 4.5 Dynamic Thresholds, Off-Hours Filtering & Hourly Comparisons — B. Off-Hours Activity Filter (Sun–Thu 18:00–08:00 & Weekends)
- File: [`50_4_5_dynamic_thresholds_off_hours_filtering_hourly_.spl`](./50_4_5_dynamic_thresholds_off_hours_filtering_hourly_.spl)

## 4.5 Dynamic Thresholds, Off-Hours Filtering & Hourly Comparisons — C. Current Hour vs. Previous Hour Volume Comparison (now vs. then)
- File: [`51_4_5_dynamic_thresholds_off_hours_filtering_hourly_.spl`](./51_4_5_dynamic_thresholds_off_hours_filtering_hourly_.spl)

## 4.6 Multi-Value File Size Extraction & Normalization (Bytes / MB) — 4.6 Multi-Value File Size Extraction & Normalization (Bytes / MB)

Splits delimited file-size strings using mvexpand, parses units (B/KB/MB), and aggregates total attachment size in MB.

- File: [`52_4_6_multi_value_file_size_extraction_normalization_2.spl`](./52_4_6_multi_value_file_size_extraction_normalization_2.spl)

## 4.7 Quarterly Server Patch Status Pivot (Q1–Q4) — 4.7 Quarterly Server Patch Status Pivot (Q1–Q4)

Combines quarterly patch management results with a master server inventory lookup.

- File: [`53_4_7_quarterly_server_patch_status_pivot_q1_q4_4_7__3.spl`](./53_4_7_quarterly_server_patch_status_pivot_q1_q4_4_7__3.spl)

## 4.8 Literal "null" Handling & HH:MM:SS / Xh Ym Zs Duration Formatting — 4.8 Literal "null" Handling & HH:MM:SS / Xh Ym Zs Duration Formatting
- File: [`54_4_8_literal_null_handling_hh_mm_ss_xh_ym_zs_durati_4.spl`](./54_4_8_literal_null_handling_hh_mm_ss_xh_ym_zs_durati_4.spl)
