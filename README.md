# GStradersClub Landing Page

## הגדרת שליחת מיילים (EmailJS)

כדי שהטופס ישלח פרטים לכתובת המייל שלך, צריך להגדיר חשבון EmailJS חינמי:

### שלב 1 — צור חשבון
כנס ל-[emailjs.com](https://www.emailjs.com) וצור חשבון חינמי (עד 200 מיילים בחודש).

### שלב 2 — חבר את ה-Gmail שלך
1. לחץ על **Email Services** → **Add New Service**
2. בחר **Gmail**
3. עקוב אחר ההוראות לחיבור החשבון

### שלב 3 — צור תבנית מייל
1. לחץ על **Email Templates** → **Create New Template**
2. הגדר:
   - **Subject:** ליד חדש מ-GStradersClub
   - **Content:**
     ```
     שם: {{from_name}}
     טלפון: {{phone}}
     ```
   - **To Email:** rann2211@gmail.com
3. לחץ **Save**

### שלב 4 — העתק את המפתחות
1. **Public Key** — נמצא תחת Account → General
2. **Service ID** — נמצא תחת Email Services
3. **Template ID** — נמצא תחת Email Templates

### שלב 5 — עדכן את ה-index.html
פתח את `index.html`, מצא בתחתית הקובץ את הקטע:

```javascript
const EMAILJS_PUBLIC_KEY  = 'YOUR_PUBLIC_KEY';
const EMAILJS_SERVICE_ID  = 'YOUR_SERVICE_ID';
const EMAILJS_TEMPLATE_ID = 'YOUR_TEMPLATE_ID';
```

והחלף את הערכים עם המפתחות שהעתקת.

---

## החלפת תמונות

### לוגו
החלף את הקובץ `assets/images/logo-placeholder.svg` בלוגו האמיתי שלך.
עדכן בשני מקומות ב-`index.html` את שם הקובץ אם שינית אותו.

### תמונות רווח
הוסף את צילומי המסך שלך לתיקיית `assets/images/` ועדכן את ה-HTML בסקשן "תוצאות אמיתיות".

---

## פריסה (Deploy)

| אפשרות | הוראות | עלות |
|--------|---------|------|
| Netlify Drop | גרור את התיקייה ל-[app.netlify.com/drop](https://app.netlify.com/drop) | חינם |
| GitHub Pages | הפעל Pages בהגדרות הריפו | חינם |
| cPanel | העלה קבצים דרך File Manager | לפי תוכנית |
