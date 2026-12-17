# Moovidos Patching – ניתוח וחתימה מחדש של APK

ריפו לניתוח ספרייה מקורית (native) ולחתימה מחדש של אפליקציית **Moovidos** (APK).

## מה יש בריפו

| קובץ | תיאור |
|---|---|
| `moovidos_unsigned_v7.apk` | קובץ ה-APK הלא חתום (כ-42MB) |
| `libnative-sec-lib_arm64.so` | הספרייה המקורית `arm64` שחולצה מה-APK (כ-363KB) |
| `.github/workflows/disasm-native-lib.yml` | Workflow **Disassemble native lib** – דיסאסמבלי של הספרייה סביב כתובת הקריסה (`0x18fb6`) בעזרת binutils/capstone |
| `.github/workflows/sign-v1-only.yml` | Workflow **Sign APK (v1 only)** – יישור וחתימה מחדש של ה-APK |

## איך זה עובד

### 1. דיסאסמבלי של הספרייה (`disasm-native-lib.yml`)
- מוריד את הספרייה, מזהה את ארכיטקטורת ה-ARM64 ומריץ דיסאסמבלי (objdump/capstone) סביב הכתובת שבה קרתה הקריסה (`0x18fb6`) כדי להבין את הזרימה בקוד.
- מעלה את פלט הדיסאסמבלי כ-Artifact.

### 2. חתימה מחדש (`sign-v1-only.yml`)
- מריץ `zipalign` על ה-APK.
- חותם עם `apksigner` בחתימת **v1 בלבד** במפתח debug (נדרש עבור מכשירי Android ישנים יותר, למשל Android 4.4, שלא תומכים בחתימות v2/v3).
- מאמת את החתימה ומעלה את ה-APK החתום כ-Artifact בשם `moovidos_v1only_signed`.

## הפעלה

כל אחד מה-workflows מופעל ידנית מתוך לשונית **Actions** (`Run workflow`).

> מיועד למחקר/טיפול באפליקציה שבבעלותكم או ברשותכם; אין להשתמש בזה לעקיפת הגנות של אפליקציות של אחרים.
