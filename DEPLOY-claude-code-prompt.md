# פריסת האתר ל-GitHub Pages עם Claude Code

מסמך זה מכיל את כל מה שצריך כדי להעלות את **מדריך פסיכופיזיולוגיה** ללייב.
יש בו שני חלקים: (1) הוראות הכנה קצרות שאתה עושה, (2) הפרומפט שמדביקים ל-Claude Code.

---

## חלק 1 — מה לעשות לפני שמריצים את Claude Code

### א. הורד את תיקיית האתר
הורד את כל התיקייה `physiological-guide/` שצורפה לצ'אט. ודא שיש בה את כל הקבצים:

```
physiological-guide/
├── index.html
├── 404.html
├── .nojekyll          ← קובץ נסתר! ודא שהוא הורד (ראה הערה למטה)
├── README.md
├── css/shared.css
├── intro/index.html
├── intro/downloads/   ← 3 קבצי .docx (סקירות ספרות להורדה)
├── measures/index.html
├── eda/index.html
├── ecg-rsa/index.html
├── case-study/index.html
└── resources/index.html
```

> **חשוב — הקובץ `.nojekyll`:** קבצים שמתחילים בנקודה הם "נסתרים" וחלק
> ממערכות ההפעלה לא מציגות אותם. אם הוא חסר — Claude Code ייצור אותו לפי
> הפרומפט. הוא קריטי: בלעדיו GitHub Pages עלול לא להגיש נכון את התיקיות.

### ב. ודא שיש לך חשבון GitHub
אם אין — צור חשבון חינמי ב-github.com. אין צורך ליצור repository מראש;
Claude Code יכול לעשות זאת, או שתעשה זאת ידנית (הפרומפט מכסה את שתי הדרכים).

### ג. ודא ש-Claude Code מותקן ומחובר
פתח טרמינל והרץ `claude` בתוך התיקייה `physiological-guide/`.
אם צריך התקנה: `npm install -g @anthropic-ai/claude-code`.

---

## חלק 2 — הפרומפט ל-Claude Code

פתח את Claude Code **בתוך** התיקייה `physiological-guide/` והדבק את ההודעה הבאה:

---

```
אני רוצה לפרוס את האתר הזה ל-GitHub Pages. זה אתר סטטי (HTML/CSS/JS
vanilla, ללא build step, ללא npm) בעברית RTL — מדריך פסיכופיזיולוגיה
למעבדה אקדמית. כל הקבצים כבר מוכנים בתיקייה הזו.

הקשר על המבנה:
- index.html בroot הוא עמוד הנחיתה (CSS שלו inline).
- intro/, measures/, eda/, ecg-rsa/, case-study/, resources/ — כל אחד
  עם index.html משלו. intro/ מלא; השאר שלדים עם placeholders.
- intro/downloads/ מכיל 3 קבצי .docx (סקירות ספרות להורדה מהעמוד) —
  קבצים בינאריים, ודא שהם נכללים ב-git add ולא מסוננים.
- css/shared.css משותף ל-5 הסקשנים הפנימיים (לא ל-index.html ולא ל-intro/).
- 404.html ו-.nojekyll נמצאים בroot.
- הקישורים בין הדפים הם יחסיים (../measures/ וכו'). אל תשנה אותם.

מה אני צריך שתעשה, צעד אחר צעד:

1. ודא תקינות:
   - בדוק ש-.nojekyll קיים בroot. אם לא — צור קובץ ריק בשם .nojekyll.
   - ודא שכל הקישורים היחסיים בין הדפים מצביעים על קבצים קיימים.
   - אל תשנה את עיצוב האתר, את ה-CSS, או את התוכן. זו פריסה בלבד.

2. אתחל git ועשה commit:
   - git init (אם עוד לא אותחל)
   - הוסף .gitignore סביר לפרויקט סטטי (למשל .DS_Store, Thumbs.db)
   - git add של כל הקבצים כולל .nojekyll ו-404.html
   - commit עם הודעה ברורה כמו "Initial deploy: psychophysiology guide"

3. צור repository ב-GitHub ודחוף:
   - אם gh CLI מותקן ומחובר: צור repo ציבורי בשם physio-guide ודחוף לbranch main.
   - אם gh לא זמין: עצור ותן לי הוראות מדויקות איך ליצור repo ידנית
     ב-github.com ואיזה git remote add + git push פקודות להריץ.

4. הפעל GitHub Pages:
   - אם אתה יכול דרך gh API — הגדר Pages source לbranch main, תיקיית root.
   - אחרת — תן לי הוראות בדיוק איפה ללחוץ:
     Settings → Pages → Source: Deploy from a branch → main → /(root) → Save.

5. בסיום — תן לי:
   - את כתובת ה-URL הסופית של האתר
     (https://<username>.github.io/physio-guide/)
   - תזכורת שהפריסה לוקחת 1-2 דקות עד שעולה
   - איך לדחוף עדכונים בעתיד (git add → commit → push, ו-Pages מתעדכן לבד)

הערות חשובות:
- אל תשתמש בשום framework, bundler או build step. הקבצים מוגשים כמו שהם.
- אל תיגע בתוכן או בעיצוב — רק פריסה.
- אם משהו לא ברור, שאל אותי לפני שאתה משנה קבצים.
```

---

## חלק 3 — אחרי הפריסה

### עדכון תוכן בעתיד
כשנמשיך לבנות סקשנים (2–6) ותרצה לעדכן את האתר החי, התהליך פשוט:

1. החלף את הקובץ הרלוונטי בתיקייה המקומית (למשל `eda/index.html` חדש).
2. בטרמינל, בתוך התיקייה:
   ```
   git add .
   git commit -m "Update EDA section"
   git push
   ```
3. GitHub Pages יתעדכן אוטומטית תוך 1–2 דקות.

או פשוט פתח שוב את Claude Code ובקש: "החלפתי את eda/index.html, דחוף את העדכון".

### דומיין מותאם (אופציונלי)
אם בעתיד תרצה כתובת משלך (למשל `physio-guide.biu.ac.il`), זה מתווסף
דרך Settings → Pages → Custom domain. לא נדרש עכשיו.

---

## למה הבחירות האלה

- **GitHub Pages** — חינמי, אמין, מתאים בול לאתר סטטי, ומשתלב ישירות עם
  git כך שכל `push` מעדכן את האתר. אין שרת לתחזק.
- **`.nojekyll`** — GitHub Pages מריץ כברירת מחדל את Jekyll, שמתעלם מקבצים
  ותיקיות מסוימים. הקובץ הזה מכבה את זה ומבטיח שכל התיקיות (intro/, eda/ וכו')
  יוגשו בדיוק כמו שהן.
- **404.html** — GitHub Pages מגיש אותו אוטומטית על קישור שבור, במקום עמוד
  שגיאה גנרי. עיצבנו אותו בסגנון האתר.
- **ללא build step** — האתר הוא HTML/CSS/JS טהור, אז אין מה לקמפל. זה הופך
  את הפריסה למיידית ואת התחזוקה לפשוטה.
