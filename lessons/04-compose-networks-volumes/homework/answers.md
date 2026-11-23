# שיעורי בית 4: תשובות

1. Compose מחבר את כל ה-services לרשת אחת, ובה כל service מוצא את האחרים לפי השם.
   stats פונה ל-`http://backend:5000` דרך הרשת הפנימית, בלי צורך ב-`ports`.
   הדפדפן לא מגיע ל-backend ישירות: הוא פונה ל-Nginx ב-`localhost:8080`,
   ו-Nginx מעביר את בקשות `/api/` ל-backend.

2. אחרי `down` ואז `up` המוצרים נשארים. הם שמורים ב-named volume (`postgres-data`),
   ו-`down` מוחק רק את ה-containers ואת הרשת. `down -v` מוחק גם את ה-named volumes,
   ולכן כל המוצרים נמחקים.

3. זה bind mount. יודעים לפי הצד השמאלי: הוא נתיב (`../sql/init.sql`) ולא שם.
   אם משנים את `init.sql` אחרי שהמסד כבר נוצר, לא קורה כלום: postgres מריץ אותו
   רק בהפעלה הראשונה, כשה-volume ריק. כדי שהשינוי ייכנס צריך `down -v` ואז `up`.

4. הרשת נקראת `docker_default` וה-volume נקרא `docker_postgres-data`.
   Compose מוסיף לפני כל שם את שם הפרויקט, שהוא שם התיקייה של הקובץ (`docker`).
   `default` הוא השם של הרשת ש-Compose יוצר לבד, ו-`postgres-data` הוא השם שנתתי ב-`volumes`.

5. ב-image הסופי יש רק Nginx, הקבצים מ-`dist` ו-`nginx.conf`. אין בו Node, אין `build.js`
   ואין את קובצי המקור. אין `CMD` כי הוא עובר בירושה מה-image של nginx, שכבר יודע
   להפעיל את Nginx. ל-stats לא צריך multi-stage כי אין לו שלב בנייה: הוא צריך
   Node גם בזמן הריצה, ואין לו חבילות להתקין.

6. single: ___MB, multi: ___MB, kitchen: ___MB.
   multi כמעט בגודל של single כי שניהם מבוססים על `nginx:1.30-alpine` ומכילים
   רק כמה קבצי אתר קטנים. ה-Node של שלב הבנייה לא נכנס ל-image הסופי.
   kitchen גדול כי הוא מבוסס על `node:24-alpine`.

7. Nginx בוחר את ה-location עם הקידומת הארוכה ביותר שמתאימה. `/api/stats` ארוך
   מ-`/api/`, ולכן הבקשה הולכת ל-stats. בגלל הלוכסן בסוף `http://backend:5000/`,
   Nginx מחליף את `/api/` ב-`/`, ו-`/api/products` מגיע ל-backend בתור `/products`.
