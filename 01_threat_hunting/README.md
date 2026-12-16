# 1. זיהוי איומים וציד איומים (Threat Hunting)

## 1.1 חקירת קפיצה חריגה בלוגים של Blue Coat — א. השוואת נפח מול Baseline של 7 ימים (חציון ואחוזון 95)

מאתר חריגות נפח חדות (כגון קפיצה מ-4M ל-300M אירועים ביום) ברמת host ו-source באמצעות tstats מהיר.

- הקובץ: [`01_1_1_blue_coat_baseline_7_95.spl`](./01_1_1_blue_coat_baseline_7_95.spl)

## 1.1 חקירת קפיצה חריגה בלוגים של Blue Coat — ב. זיהוי אירועים כפולים (Duplicate Events)

בודק אם הקפיצה נובעת משליחה כפולה של אותם לוגים מאותו שרת או ממספר מקורות באמצעות חתימת md5(_raw).

- הקובץ: [`02_1_1_blue_coat_duplicate_events.spl`](./02_1_1_blue_coat_duplicate_events.spl)

## 1.1 חקירת קפיצה חריגה בלוגים של Blue Coat — ג. בדיקת השהיית אינדוקס וירידה בכיסוי שדות

מודד פערים בין זמן האירוע לזמן האינדוקס (_indextime - _time) ובודק אם שדות מפתח הפסיקו להתפענח.

- הקובץ: [`03_1_1_blue_coat.spl`](./03_1_1_blue_coat.spl)

## 1.1 חקירת קפיצה חריגה בלוגים של Blue Coat — ד. צבירת כתובות IP פרטיות לפי סאב-נט (/24 ו-/16)

מסכם כתובות מקור פנימיות ב-Blue Coat וממפה אילו תת-רשתות מייצרות את מספר המשתמשים/כתובות הייחודיים הגבוה ביותר.

- הקובץ: [`04_1_1_blue_coat_ip_24_16.spl`](./04_1_1_blue_coat_ip_24_16.spl)

## 1.2 זיהוי DNS Tunneling (datamodel=Network_Resolution.DNS) — א. שאילתות DNS ארוכות במיוחד

מאתר שאילתות העוברות את אורך 100 התווים — אינדיקציה קלאסית להעברת מידע מקודד בתוך תתי-דומיינים.

- הקובץ: [`05_1_2_dns_tunneling_datamodel_network_resolution_dns.spl`](./05_1_2_dns_tunneling_datamodel_network_resolution_dns.spl)

## 1.2 זיהוי DNS Tunneling (datamodel=Network_Resolution.DNS) — ב. זיהוי פרצי תעבורת DNS לפי חריגת Z-Score

מחשב ממוצע וסטיית תקן לכל תחנת קצה בחלונות של 30 שניות ומסמן קפיצות חריגות (zscore > 3).

- הקובץ: [`06_1_2_dns_tunneling_datamodel_network_resolution_dns.spl`](./06_1_2_dns_tunneling_datamodel_network_resolution_dns.spl)

## 1.2 זיהוי DNS Tunneling (datamodel=Network_Resolution.DNS) — ג. שילוב אנטרופיה, אורך תת-דומיין ורשומות נדירות (TXT/NULL)

משלב אנטרופיה גבוהה של תת-הדומיין עם אורך חריג או שימוש ברשומות TXT ו-NULL המשמשות לעיתים קרובות בתעלות C2.

- הקובץ: [`07_1_2_dns_tunneling_datamodel_network_resolution_dns.spl`](./07_1_2_dns_tunneling_datamodel_network_resolution_dns.spl)

## 1.3 זיהוי DNS Beaconing, דומיינים חשודים ושרתי DNS לא מורשים — א. זיהוי DNS Beaconing לפי שונות מרווחי זמן

מחשב את הפער (gap) בין שאילתות עוקבות לאותו דומיין ומאתר תקשורת מחזורית קבועה עם שונות נמוכה (VarianceBeaconTime < 60).

- הקובץ: [`08_1_3_dns_beaconing_dns_dns_beaconing.spl`](./08_1_3_dns_beaconing_dns_dns_beaconing.spl)

## 1.3 זיהוי DNS Beaconing, דומיינים חשודים ושרתי DNS לא מורשים — ב. זיהוי דומיינים חשודים (אורך, ספרות, TLD חריג ו-Base64)

מסנן שאילתות DNS לפי תתי-דומיינים המקודדים ב-Base64 בתוך תגובות או רשומות TXT.

- הקובץ: [`09_1_3_dns_beaconing_dns_tld_base64.spl`](./09_1_3_dns_beaconing_dns_tld_base64.spl)

## 1.3 זיהוי DNS Beaconing, דומיינים חשודים ושרתי DNS לא מורשים — ג. איתור שרתי DNS לא מורשים

משווה את כתובות היעד של תעבורת DNS מול רשימת השרתים המורשים ב-Lookup.

- הקובץ: [`10_1_3_dns_beaconing_dns_dns.spl`](./10_1_3_dns_beaconing_dns_dns.spl)

## 1.4 ניטור Windows, Kerberos וזיהוי Punycode — א. גישה מרחוק לשיתופים ניהוליים ב-Windows (RDP + Admin Shares)

מצליב חיבורי RDP (EventCode=1149, 4624 מסוג 10/7) עם גישה לשיתופים ניהוליים (EventCode=5140 ל-C$, Admin$ וכו') לפי אותו משתמש ו-Logon_ID.

- הקובץ: [`11_1_4_windows_kerberos_punycode_windows_rdp_admin_sh.spl`](./11_1_4_windows_kerberos_punycode_windows_rdp_admin_sh.spl)

## 1.4 ניטור Windows, Kerberos וזיהוי Punycode — ב. זיהוי שימוש אפשרי ב-Golden Ticket (אנומליות Kerberos)

מזהה דפוסי הצפנה ודגלים חריגים בכרטיסי Kerberos (4768, 4769) המשולבים עם הרשאות גבוהות (4672) והתחברות (4624).

- הקובץ: [`12_1_4_windows_kerberos_punycode_golden_ticket_kerber.spl`](./12_1_4_windows_kerberos_punycode_golden_ticket_kerber.spl)

## 1.4 ניטור Windows, Kerberos וזיהוי Punycode — ג. ניסיונות התחברות כושלים לחשבונות לא קיימים

מזהה סריקות משתמשים או תקיפות Brute Force המכוונות לחשבונות שאינם קיימים (Sub_Status=0xC0000064).

- הקובץ: [`13_1_4_windows_kerberos_punycode.spl`](./13_1_4_windows_kerberos_punycode.spl)

## 1.4 ניטור Windows, Kerberos וזיהוי Punycode — ד. זיהוי דומיינים מסוג Punycode (^xn--)

מאתר כתובות נמענים המשתמשות בקידוד Punycode (טכניקה נפוצה בהתחזות / Homograph Phishing).

- הקובץ: [`14_1_4_windows_kerberos_punycode_punycode_xn.spl`](./14_1_4_windows_kerberos_punycode_punycode_xn.spl)
