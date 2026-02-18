# Risk Assessment

| Unnamed: 0 | Risk Card | Type | Probability | Impact | Effect | Mitigation Plan / Contingency Plan |
|------------|-----------|------|------------|--------|--------|------------------------------------|
| 1 | AI Cloud Chat Integration Issues | Technical | High | High | עיכוב בפיתוח חלק מפונקציות הצ’אט והסתמכות זמנית על פתרונות פשוטים יותר | ביצוע בדיקות מוקדמות ואבטיפוס, ובמקרה הצורך מעבר לפתרון פשוט יותר זמנית |
| 2 | Login & Authorization Errors | Security / Process | Medium | High | כשל אבטחה או אי־עמידה בדרישת ליבה של המערכת | שימוש במנגנון אימות מאובטח ובדיקות הרשאה, והגבלת גישה לפי תפקידים |
| 3 | Multi-language UI Direction Issues | UX / Technical | Low | Medium | ממשק לא שמיש ועיכוב במסירת הפרויקט | יישום i18n ובדיקות RTL/LTR מוקדמות, והגבלת הממשק לשפה אחת בשלב ראשון |
| 4 | Speech-to-Text Accuracy Problems | Technical | High | High | שגיאות בהבנת דברי הסטודנטית ופגיעה משמעותית בחוויית השימוש | בדיקות דיוק לספק STT אמין, ומתן אפשרות קלט טקסטואלי כגיבוי |
| 5 | PDF Content Mapping Complexity | Scope / Technical | Medium | High | פגיעה ישירה באיכות הלמידה והצורך בעבודה ידנית נוספת | הגדרת מבנה תוכן ברור מראש, ושיוך ידני של חומרי לימוד במידת הצורך |
| 6 | AI Cloud Usage & Cost Limits | External | Low | Medium | צורך בהתאמות מערכת או צמצום היקף השימוש | מעקב אחר שימוש והגבלת משאבים, וצמצום תכונות במידת הצורך |
| 7 | Frequent Database Schema Changes | Technical | Medium | Medium | עבודת פיתוח חוזרת (Rework) ואובדן זמן | תכנון מוקדם של סכמת DB, וביצוע ריפקטור מבוקר בעת שינוי |
| 8 | Student Data Privacy Risks | Security | Low | High | דחיית הפרויקט אקדמית או חשיפה לבעיות משפטיות | הצפנת נתונים ובקרת גישה מחמירה, והשבתת פונקציות שאינן נדרשות |
| 9 | Delayed Team Decisions | Process | Low | Medium | עצירת פיתוח או מימוש פונקציות שאינן נדרשות | הגדרת אחריות ברורה ופגישות קבועות, וקבלת החלטות מהירה |
