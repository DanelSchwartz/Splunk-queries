# 2. ממשל, בקרה, REST API ובריאות פלטפורמה

## 2.1 ביקורת שינויים, הרשאות ופענוח _audit — א. ניטור עריכות ב-Dashboards ובהתראות

עוקב אחר כל פעולת עריכה מאושרת ומסווג בין שינוי התראה/חיפוש שמור לבין שינוי דשבורד.

- הקובץ: [`15_2_1_audit_dashboards.spl`](./15_2_1_audit_dashboards.spl)

## 2.1 ביקורת שינויים, הרשאות ופענוח _audit — ב. ניטור בעלי הרשאת | delete ושימוש בפועל בפקודה

שאילתה כפולה לאיתור משתמשים בעלי יכולת מחיקה וניטור הרצות בפועל של הפקודה בסביבה.

- הקובץ: [`16_2_1_audit_delete.spl`](./16_2_1_audit_delete.spl)

## 2.1 ביקורת שינויים, הרשאות ופענוח _audit — ב. ניטור בעלי הרשאת | delete ושימוש בפועל בפקודה

שאילתה כפולה לאיתור משתמשים בעלי יכולת מחיקה וניטור הרצות בפועל של הפקודה בסביבה.

- הקובץ: [`17_2_1_audit_delete_2.spl`](./17_2_1_audit_delete_2.spl)

## 2.1 ביקורת שינויים, הרשאות ופענוח _audit — ג. חילוץ מלא של מחרוזת search= מקוננת מתוך _audit

משתמש בהתאמה חמדנית (.*) עד סמן הסיום הקבוע , incomplete_bucket_maps= כדי למנוע קטיעה כאשר השאילתה מכילה search= פנימי.

- הקובץ: [`18_2_1_audit_search_audit.spl`](./18_2_1_audit_search_audit.spl)

## 2.2 מיפוי נכסים, Lookups ואינדקסים — א. איתור כל ההתראות והדשבורדים המפנים ל-Lookup ספציפי

סורק את כל החיפושים השמורים והדשבורדים כדי לאתר תלות בקובץ CSV מסוים לפני עדכון או מחיקה.

- הקובץ: [`19_2_2_lookups_lookup.spl`](./19_2_2_lookups_lookup.spl)

## 2.2 מיפוי נכסים, Lookups ואינדקסים — ב. מיפוי Lookup-ים בקריאה מול כתיבה מתוך חיפושים שמורים

מסווג כל שימוש ב-Lookup לפי פעולת קריאה (lookup / inputlookup) או כתיבה (outputlookup).

- הקובץ: [`20_2_2_lookups_lookup.spl`](./20_2_2_lookups_lookup.spl)

## 2.2 מיפוי נכסים, Lookups ואינדקסים — ג. מיפוי כלל האינדקסים שבשימוש (והיקף השימוש באפליקציה)

מאתר את כל האינדקסים המופיעים בהתראות, בדשבורדים ובחיפושים שמורים (ללא אינדקסים פנימיים _*).

- הקובץ: [`21_2_2_lookups.spl`](./21_2_2_lookups.spl)

## 2.3 ולידציית Sourcetype, ביצועים, SLA ורישוי — א. דוח מצב אינדקס: Retention, נפח נוכחי ואחוז תפוסה (rest /services/data/indexes)
- הקובץ: [`22_2_3_sourcetype_sla_retention_rest_services_data_in.spl`](./22_2_3_sourcetype_sla_retention_rest_services_data_in.spl)

## 2.3 ולידציית Sourcetype, ביצועים, SLA ורישוי — ב. בדיקת עיכוב אינדוקס וקטיעת אירועים (Dashboard 004)

מציג את אחוזון העיכוב (perc99.9) ומאתר את אורך האירוע המקסימלי (len(_raw)) לבדיקת קרבה למגבלת TRUNCATE.

- הקובץ: [`23_2_3_sourcetype_sla_dashboard_004.spl`](./23_2_3_sourcetype_sla_dashboard_004.spl)

## 2.3 ולידציית Sourcetype, ביצועים, SLA ורישוי — ב. בדיקת עיכוב אינדוקס וקטיעת אירועים (Dashboard 004)

מציג את אחוזון העיכוב (perc99.9) ומאתר את אורך האירוע המקסימלי (len(_raw)) לבדיקת קרבה למגבלת TRUNCATE.

- הקובץ: [`24_2_3_sourcetype_sla_dashboard_004_2.spl`](./24_2_3_sourcetype_sla_dashboard_004_2.spl)

## 2.3 ולידציית Sourcetype, ביצועים, SLA ורישוי — ג. סיכום כיסוי שדות וסוגי נתונים (fieldsummary)

מנתח עד 100,000 אירועים ומחזיר אחוז כיסוי (coverage) וסיווג לסוג נתונים (Number / String) לכל שדה.

- הקובץ: [`25_2_3_sourcetype_sla_fieldsummary.spl`](./25_2_3_sourcetype_sla_fieldsummary.spl)

## 2.3 ולידציית Sourcetype, ביצועים, SLA ורישוי — ד. התראת SLA על Sourcetype שהפסיק לדווח + ניטור רישוי יומי

משווה את זמן האירוע האחרון ב-tstats מול סף הדיווח המוגדר בקובץ SLA.

- הקובץ: [`26_2_3_sourcetype_sla_sla_sourcetype.spl`](./26_2_3_sourcetype_sla_sla_sourcetype.spl)

## 2.3 ולידציית Sourcetype, ביצועים, SLA ורישוי — ד. התראת SLA על Sourcetype שהפסיק לדווח + ניטור רישוי יומי

משווה את זמן האירוע האחרון ב-tstats מול סף הדיווח המוגדר בקובץ SLA.

- הקובץ: [`27_2_3_sourcetype_sla_sla_sourcetype_2.spl`](./27_2_3_sourcetype_sla_sla_sourcetype_2.spl)
