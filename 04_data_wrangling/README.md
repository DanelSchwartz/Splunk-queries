# 4. עיבוד נתונים וטכניקות SPL מתקדמות

## 4.1 נרמול כתובות Gmail/Googlemail והצלבה מול רשימת מעקב — 4.1 נרמול כתובות Gmail/Googlemail והצלבה מול רשימת מעקב

מסיר כינויי +alias, מאחד googlemail.com ל-gmail.com ומסיר נקודות משם המשתמש (Dot-Trick) לפני ההצלבה.

- הקובץ: [`32_4_1_gmail_googlemail_4_1_gmail_googlemail_7.spl`](./32_4_1_gmail_googlemail_4_1_gmail_googlemail_7.spl)

## 4.2 פענוח תווי Unicode מקודדים ב-HTML (&#code;) — 4.2 פענוח תווי Unicode מקודדים ב-HTML (&#code;)

מחלץ קודים מספריים של תווי HTML ומחליף אותם בתו המפוענח מתוך טבלת Lookup.

- הקובץ: [`33_4_2_unicode_html_code_4_2_unicode_html_code_8.spl`](./33_4_2_unicode_html_code_4_2_unicode_html_code_8.spl)

## 4.3 בניית מטריצת Host לפי ימים (xyseries) — 4.3 בניית מטריצת Host לפי ימים (xyseries)

מסדר מדד יומי בטבלה דו-ממדית שבה השורות הן תאריכים והעמודות הן שמות השרתים.

- הקובץ: [`34_4_3_host_xyseries_4_3_host_xyseries_9.spl`](./34_4_3_host_xyseries_4_3_host_xyseries_9.spl)

## 4.4 מעקב מעברי ערכים וזיהוי שינויים חוזרים (streamstats & mvjoin) — א. איחוד ערכים מרובי-שורות והשוואה לערך קודם
- הקובץ: [`35_4_4_streamstats_mvjoin.spl`](./35_4_4_streamstats_mvjoin.spl)

## 4.4 מעקב מעברי ערכים וזיהוי שינויים חוזרים (streamstats & mvjoin) — ב. זיהוי שינויים חוזרים של מזהים לאורך 3 חודשים (dc(ID_VALUE) > 7)
- הקובץ: [`36_4_4_streamstats_mvjoin_3_dc_id_value_7.spl`](./36_4_4_streamstats_mvjoin_3_dc_id_value_7.spl)

## 4.4 מעקב מעברי ערכים וזיהוי שינויים חוזרים (streamstats & mvjoin) — ג. השוואת נפח שעתי נוכחי מול שעה קודמת (now vs then)
- הקובץ: [`37_4_4_streamstats_mvjoin_now_vs_then.spl`](./37_4_4_streamstats_mvjoin_now_vs_then.spl)

## 4.5 פירוק גדלי קבצים מרובים וסיכום לנפח אחיד (Bytes / MB) — 4.5 פירוק גדלי קבצים מרובים וסיכום לנפח אחיד (Bytes / MB)

מפרק מחרוזת המכילה מספר קבצים וגדלים (mvexpand), ממיר ליחידות Bytes ומחשב סך הכל במגה-בייט.

- הקובץ: [`38_4_5_bytes_mb_4_5_bytes_mb_2.spl`](./38_4_5_bytes_mb_4_5_bytes_mb_2.spl)

## 4.6 פיבוט סטטוס עדכוני שרתים רבעוני (Q1–Q4) — 4.6 פיבוט סטטוס עדכוני שרתים רבעוני (Q1–Q4)

מאחד נתוני סריקה עם רשימת שרתים מ-Lookup ומסכם סטטוס עדכון לפי רבעון.

- הקובץ: [`39_4_6_q1_q4_4_6_q1_q4_3.spl`](./39_4_6_q1_q4_4_6_q1_q4_3.spl)

## 4.7 טיפול בערכי "null" מילוליים ופרמוט השהיה ל-Xh Ym Zs — 4.7 טיפול בערכי "null" מילוליים ופרמוט השהיה ל-Xh Ym Zs
- הקובץ: [`40_4_7_null_xh_ym_zs_4_7_null_xh_ym_zs_4.spl`](./40_4_7_null_xh_ym_zs_4_7_null_xh_ym_zs_4.spl)
