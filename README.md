# Screen Time Mini

מונה זמן שימוש קטן, חינמי ומקומי למחשבי Windows 10/11 ו־Linux Mint בסביבת X11.

## בעברית

### מה התוכנה עושה?
Screen Time Mini מודדת את זמן השימוש הפעיל במחשב ושומרת את הנתונים במחשב עצמו בלבד.

- **השורה הראשונה:** זמן השימוש מאז הפעלת התוכנה הנוכחית. היא מתחילה מאפס בכל פתיחה מחדש.
- **השורה השנייה:** סך זמן השימוש באותו יום, כולל הפעלות קודמות. הנתון נשמר גם אחרי סגירת התוכנה או הפעלה מחדש של המחשב.
- הזמן נספר רק כאשר הייתה פעילות מקלדת או עכבר במהלך שלוש הדקות האחרונות.
- אם התוכנה נשארת פתוחה בחצות, הסיכום היומי מתחלף ליום החדש, ומונה ההפעלה הנוכחית ממשיך.

### חלונית הסיכום
לחיצה על אחת משורות המונה פותחת חלון סיכום ובו:
- זמן שימוש היום, השבוע והחודש.
- פירוט מקטעי השימוש של היום, עם שעת התחלה, שעת סיום ומשך הזמן שנספר בפועל.
- ציר זמן יומי שמציג מתי התרחשו מקטעי השימוש.
- ב־Windows יש בחלון כפתור אחד להגדלה ולהחזרה; ב־Linux משתמשים בכפתור המקורי של מנהל החלונות.

### התקנה והפעלה

**Linux Mint**
1. הורידו את הקובץ `ScreenTimeMini` מעמוד [Releases](https://github.com/avicp2023/screen-time-mini/releases).
2. התקינו את כלי זיהוי חוסר הפעילות:
   ```bash
   sudo apt update
   sudo apt install xprintidle
   ```
3. מתוך תיקיית ההורדות הפעילו:
   ```bash
   cd ~/Downloads
   chmod +x ScreenTimeMini
   ./ScreenTimeMini
   ```
4. בהפעלה הראשונה התוכנה נרשמת להפעלה אוטומטית בכניסה הבאה למחשב.

נדרשת סביבת X11 (לא Wayland). הקובץ המוכן מיועד ל־Linux x86-64.

**Windows 10/11**
1. הורידו את `ScreenTimeMini.exe` מעמוד [Releases](https://github.com/avicp2023/screen-time-mini/releases).
2. פתחו את תיקיית ההורדות והפעילו את הקובץ בלחיצה כפולה.
3. בהפעלה הראשונה התוכנה נרשמת להפעלה אוטומטית בכניסה הבאה ל־Windows.

אין צורך להתקין Python או להפעיל הרשאות מנהל.

### מזעור וסגירה
- לחיצה על **−** ממזערת לשורת המשימות, והספירה ממשיכה.
- לחיצה על **X** סוגרת את התוכנה ועוצרת את מונה ההפעלה הנוכחית.
- סך השימוש היומי נשמר גם לאחר סגירה ופתיחה מחדש.

### פרטיות ומיקום הנתונים
אין צורך בחשבון משתמש או בחיבור לאינטרנט. אין שרת, מעקב, פרסומות או אחסון בענן. הנתונים נשמרים במסד נתונים מקומי:
- Windows: `%APPDATA%/ScreenTimeMini/usage.sqlite3`
- Linux: `~/.local/share/ScreenTimeMini/usage.sqlite3`

---

## English

A small, free, local-only active computer-use timer for Windows 10/11 and Linux Mint (X11).

### How the counters work
- **Top line:** active computer-use time since the current app launch. It starts at zero whenever the app is opened.
- **Second line:** total active-use time for the current calendar day, including earlier launches that day. It is saved locally and survives app closure and computer restarts.
- Time is counted only when there has been keyboard or mouse activity within the last three minutes.
- If the app remains open through midnight, the daily total switches to the new day while the current-launch counter continues.

### Summary window
Click either counter row to open a report showing:
- Totals for today, the current week and the current month.
- Each recorded usage range for today, with its start time, end time and counted duration.
- A 24-hour timeline showing when usage occurred.
- On Windows, one in-window Enlarge/Restore control. On Linux, the native window-manager control is used.

### First launch

**Linux Mint**
1. Download `ScreenTimeMini` from [Releases](https://github.com/avicp2023/screen-time-mini/releases).
2. Install the idle-detection utility:
   ```bash
   sudo apt update
   sudo apt install xprintidle
   ```
3. Run it from Downloads:
   ```bash
   cd ~/Downloads
   chmod +x ScreenTimeMini
   ./ScreenTimeMini
   ```
4. On first launch, the app registers itself for automatic startup at the next login.

Requires an X11 session (not Wayland); the standalone build targets 64-bit x86 Linux.

**Windows 10/11**
1. Download `ScreenTimeMini.exe` from [Releases](https://github.com/avicp2023/screen-time-mini/releases).
2. Double-click the downloaded file.
3. On first launch, the app registers itself to start automatically when you next sign in.

No Python installation or administrator permissions are required.

### Minimize and close
- **Minimize (−):** minimizes to the taskbar while counting continues.
- **Close (X):** exits the app and stops the current-launch counter.
- The daily total remains saved after closing, reopening or restarting the computer.

### Privacy and data location
No account or internet connection is needed. The app has no server, telemetry, ads or cloud storage. All usage data stays in a local SQLite database:
- Windows: `%APPDATA%/ScreenTimeMini/usage.sqlite3`
- Linux: `~/.local/share/ScreenTimeMini/usage.sqlite3`
