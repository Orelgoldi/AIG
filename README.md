# AIG × קבוצת הדסטארט — דף נחיתה לביטוח רכב חברתי

דף נחיתה רספונסיבי (RTL, עברית) לשיתוף הפעולה בין **קבוצת הדסטארט** ל‑**AIG** לביטוח רכב חברתי.
חלק מכל פרמיה נתרם חזרה לקהילה ב‑Giveback.

## תוכן
- `index.html` — הדף עצמו, קובץ עצמאי יחיד (HTML + CSS + JS מוטמעים).
- `assets/` — תמונת הירו והלוגואים.

## טכנולוגיה
- HTML/CSS סטטי, ללא שלב בנייה (build).
- פונטים: Rubik + Assistant (Google Fonts), אייקונים: Phosphor.
- אנימציות: GSAP + ScrollTrigger (נטענים מ‑CDN), עם כיבוד `prefers-reduced-motion`.

## הרצה מקומית
פתיחה ישירה של `index.html` בדפדפן, או הרצת שרת סטטי:

```bash
python3 -m http.server 4173
# http://localhost:4173
```

## פריסה
אפשר לארח בכל אחסון סטטי (GitHub Pages, Netlify, Cloudflare Pages וכו').
ה‑CTA מפנה לטופס בדיקת המחיר של AIG:
`https://sales.aig.co.il/auto/opening?affiliate=HeadStart`
