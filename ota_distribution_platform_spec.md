# Generic OTA Distribution Platform

## System Architecture & Technical Specification

**Status:** Draft\
**Version:** 1.0\
**Date:** 2026-12-21

------------------------------------------------------------------------

## 1. Overview

המערכת נועדה להפיץ ולעדכן מידע (Dictionaries / Configurations) באופן
דינמי למערכות לקוח סגורות, שאין אפשרות ליזום אליהן תקשורת מבחוץ.

משתמשים ינהלו ויפרסמו Dictionaries בסביבה פנימית. התוכן יועבר לשרת
חיצוני המשמש כנקודת הפצה (Distribution Server), שממנו מערכות הלקוח ימשכו
עדכונים באופן יזום.

הפתרון מבוסס על מודל **Pull** ולא על Push ישיר אל הלקוחות.

### מטרות מרכזיות

-   הפצת מידע דינמית למערכות לקוח סגורות.
-   תמיכה במגוון מבני מידע וסוגי Dictionaries, ללא תלות בפורמט מסוים.
-   תמיכה בקבצים בגודל של עד 10MB.
-   תמיכה במספר גרסאות פעילות במקביל עבור אותו Dictionary.
-   ניהול TTL עצמאי לכל גרסה.
-   צמצום החשיפה לרשת החיצונית: שירות יחיד בלבד בסביבת הלקוח ייזום
    תקשורת החוצה.
-   ארכיטקטורה מודולרית הניתנת להרחבה.

## 2. High-Level Architecture

המערכת מורכבת משלושה אזורים עיקריים.

### 2.1 Internal Management System

מערכת הניהול הפנימית מאפשרת למשתמשים:

-   ליצור ולנהל Dictionaries.
-   להעלות תוכן חדש ולנהל גרסאות.
-   להגדיר TTL ומדיניות תפוגה.
-   לפרסם עדכונים לשרת ההפצה.
-   להגדיר אילו גרסאות יהיו זמינות להפצה.
-   לצפות בסטטוס הפרסום וההפצה.

### 2.2 External Distribution Server

שרת חיצוני המשמש כנקודת הפצה מרכזית, בדומה ל-CDN.

תחומי אחריות:

-   קבלת עדכונים מהמערכת הפנימית.
-   אחסון Metadata, גרסאות וקבצים.
-   חשיפת API מאובטח למערכות הלקוח.
-   הגשת Manifest המתאר את התוכן והגרסאות הזמינות.
-   הגשת קבצים בגודל של עד 10MB.
-   תמיכה במספר לקוחות ובקשות במקביל.
-   הפרדת נתונים והרשאות בין לקוחות.

### 2.3 Client OTA Gateway

רכיב מקומי בסביבת הלקוח. זהו השירות היחיד שמורשה ליזום תקשורת אל השרת
החיצוני.

תחומי אחריות:

-   ביצוע Polling מול שרת ההפצה.
-   זיהוי עדכונים חדשים.
-   הורדת Dictionaries וגרסאות רלוונטיות.
-   אימות תקינות התוכן ושמירתו מקומית.
-   ניהול Cache ו-TTL.
-   חשיפת API או ממשק פנימי לשירותים המקומיים.
-   מניעת הורדות חוזרות של תוכן שלא השתנה.

שירותים אחרים בסביבת הלקוח אינם מתקשרים ישירות עם השרת החיצוני.

## 3. Architecture Diagram

``` mermaid
flowchart TB
    subgraph INTERNAL["Internal Environment"]
        USER["Management UI"]
        API["Management API"]
        STORAGE["Dictionary Storage"]
        USER --> API
        API --> STORAGE
    end

    subgraph EXTERNAL["External Environment"]
        DIST["Distribution Server"]
        CDN["Object Storage / CDN"]
        DIST --> CDN
    end

    subgraph CLIENT["Closed Client Environment"]
        OTA["Client OTA Gateway"]
        CACHE["Local Dictionary Cache"]
        A["Service A"]
        B["Service B"]
        C["Service C"]
        OTA --> CACHE
        A --> CACHE
        B --> CACHE
        C --> CACHE
    end

    STORAGE -->|"Publish updates"| DIST
    OTA -->|"Outbound HTTPS Pull"| DIST
```

**עקרונות תקשורת:**

-   Internal Management System → External Distribution Server: פרסום
    עדכונים.
-   Client OTA Gateway → External Distribution Server: משיכת עדכונים.
-   External Distribution Server → Client: אין תקשורת יזומה.
-   Local Services → Local Cache / Gateway: תקשורת פנימית בלבד.

## 4. Core Data Model

המערכת תהיה גנרית ולא תניח מבנה פנימי של Dictionary.

### 4.1 Namespace

קבוצת Dictionaries לוגית, לדוגמה: `network`, `security`,
`configuration`.

### 4.2 Dictionary

מייצג אוסף מידע בעל מזהה ייחודי.

  Field         Description
  ------------- -----------------------
  id            Unique identifier
  namespace     Logical namespace
  key           Dictionary identifier
  description   Optional description
  created_at    Creation timestamp

### 4.3 Dictionary Version

כל Dictionary יכול להכיל מספר גרסאות במקביל. גרסה שפורסמה תהיה
Immutable; שינוי תוכן ייצור Revision או Version חדשה, בהתאם למדיניות
שתיקבע.

  Field          Description
  -------------- ---------------------------------------
  version        Version identifier
  revision       Internal revision number
  content        Dictionary payload
  checksum       SHA-256 checksum
  size           File size
  created_at     Creation timestamp
  published_at   Publication timestamp
  ttl            Time to live
  expires_at     Expiration timestamp
  status         Draft / Published / Expired / Revoked

### 4.4 Example

``` json
{
  "namespace": "network",
  "key": "server-registry",
  "latest": 3,
  "versions": {
    "1": {
      "revision": 12,
      "checksum": "sha256:abc123",
      "size": 102400,
      "ttl": 86400,
      "expires_at": "2026-12-22T12:00:00Z",
      "status": "published"
    },
    "2": {
      "revision": 18,
      "checksum": "sha256:def456",
      "size": 204800,
      "ttl": 172800,
      "expires_at": "2026-12-23T12:00:00Z",
      "status": "published"
    },
    "3": {
      "revision": 21,
      "checksum": "sha256:ghi789",
      "size": 512000,
      "ttl": null,
      "expires_at": null,
      "status": "published"
    }
  }
}
```

המזהה הלוגי של פריט יהיה שילוב של
`namespace + dictionary_key + version`.

## 5. Multi-Version Support

דרישה מרכזית היא לאפשר לצרכנים שונים להשתמש במספר גרסאות של אותו
Dictionary במקביל.

לדוגמה:

  Consumer    Dictionary        Version
  ----------- ----------------- ---------
  Service A   server-registry   1
  Service B   server-registry   2
  Service C   server-registry   3

אין להניח שקיימת גרסה פעילה אחת בלבד.

### 5.1 Version Pinning

צרכן יכול לבקש גרסה ספציפית:

``` http
GET /dictionaries/server-registry/versions/2
```

### 5.2 Latest Version

צרכן יכול לבקש את הגרסה העדכנית:

``` http
GET /dictionaries/server-registry/latest
```

### 5.3 Version Discovery

קבלת רשימת הגרסאות הזמינות:

``` http
GET /dictionaries/server-registry/versions
```

### 5.4 Channels (Optional)

אפשר להוסיף Channels כגון `stable`, `legacy` ו-`beta`. כל Channel יכול
להצביע על גרסה או Revision עצמאיים, ולאפשר עדכון קבוצות צרכנים בנפרד.

מומלץ להפריד בין שלושה מושגים:

-   **Version:** גרסה לוגית של התוכן.
-   **Revision:** שינוי מסוים בתוכן תחת גרסה לוגית.
-   **Channel:** מסלול הפצה או קבוצת צרכנים.

Channels יכולים להידחות לשלב מאוחר יותר אם אינם נדרשים ב-MVP.

## 6. Manifest & Synchronization

ה-Manifest מתאר את התוכן והגרסאות הזמינות ללקוח, ומשמש בסיס לתהליך
הסנכרון.

### 6.1 Manifest Example

``` json
{
  "revision": 105,
  "generated_at": "2026-12-21T10:00:00Z",
  "dictionaries": {
    "server-registry": {
      "versions": {
        "1": {
          "revision": 12,
          "checksum": "abc123",
          "download_url": "/objects/abc123"
        },
        "2": {
          "revision": 18,
          "checksum": "def456",
          "download_url": "/objects/def456"
        }
      }
    }
  }
}
```

### 6.2 Synchronization Flow

1.  Client OTA Gateway מבצע Polling מול שרת ההפצה.
2.  השרת מחזיר Manifest עדכני בהתאם לזהות ולהרשאות הלקוח.
3.  ה-Gateway משווה בין ה-Manifest לבין המידע המקומי.
4.  מזוהות גרסאות חסרות או גרסאות שהתוכן שלהן השתנה.
5.  מתבצעת הורדה של התוכן הנדרש בלבד.
6.  מתבצעת בדיקת Checksum.
7.  התוכן נשמר מקומית, תחילה באזור זמני.
8.  לאחר אימות מוצלח, הגרסה מתפרסמת באופן אטומי לצרכנים.

### 6.3 Optimization

-   ETag או Revision לצמצום תעבורה.
-   הורדת תוכן רק כאשר ה-Checksum השתנה.
-   Conditional Requests.
-   הורדה מקבילית מבוקרת.
-   Retry במקרה של כשל.
-   הורדה לקובץ זמני ופרסום אטומי לאחר אימות.

## 7. TTL Management

לכל Dictionary Version יכול להיות TTL עצמאי.

דרישות:

-   TTL יוגדר ביחידת זמן מוסכמת, למשל שניות.
-   אפשר יהיה להגדיר גרסה ללא תפוגה (`null`).
-   יוגדר מתי מתחיל מניין ה-TTL: בזמן הפרסום או בזמן ההורדה.
-   גרסה שפג תוקפה לא תוחזר כגרסה תקפה, בהתאם למדיניות.
-   ה-Gateway יוכל לסמן או להסיר Cache מקומי של תוכן שפג תוקפו.
-   TTL יהיה עצמאי לכל גרסה.

יש להפריד בין:

-   **Content TTL:** משך הזמן שבו גרסת התוכן נחשבת תקפה.
-   **Polling Interval:** תדירות בדיקת העדכונים מול שרת ההפצה.

אלו הגדרות עצמאיות.

## 8. Client-Side Caching

ה-Gateway ישמור עותק מקומי של Dictionaries.

דרישות:

-   שמירת מספר גרסאות במקביל.
-   גישה מהירה לתוכן.
-   Cache Persistence לאחר Restart.
-   אימות Checksum.
-   תמיכה ב-TTL.
-   מניעת שימוש בגרסאות שפג תוקפן בהתאם למדיניות.
-   אפשרות לשחזור גרסה קודמת.
-   עדכון אטומי למניעת קריאת תוכן חלקי.

**אסטרטגיה מומלצת ל-MVP:** Eager Synchronization עם Subscriptions.
ה-Gateway יוריד מראש את כל הגרסאות שהוגדרו כרלוונטיות לסביבת הלקוח, ולא
את כל התוכן הקיים במערכת.

בעתיד ניתן להוסיף Lazy Synchronization, שבו גרסאות יורדו רק בעת דרישה.

## 9. API Design

ה-API להלן הוא הצעה ראשונית ויש להתאים את שמות הנתיבים, שיטות האימות
והחוזים למימוש בפועל.

### 9.1 External Distribution API

  ------------------------------------------------------------------------------------------
  Method                  Endpoint                                   Description
  ----------------------- ------------------------------------------ -----------------------
  GET                     `/manifest`                                קבלת Manifest

  GET                     `/dictionaries`                            רשימת Dictionaries
                                                                     מורשים

  GET                     `/dictionaries/{key}/versions`             רשימת גרסאות

  GET                     `/dictionaries/{key}/versions/{version}`   קבלת Metadata או תוכן
                                                                     של גרסה

  GET                     `/dictionaries/{key}/latest`               קבלת הגרסה העדכנית

  GET                     `/objects/{checksum}`                      הורדת תוכן
  ------------------------------------------------------------------------------------------

### 9.2 Internal Management API

  --------------------------------------------------------------------------------------------------
  Method                  Endpoint                                           Description
  ----------------------- -------------------------------------------------- -----------------------
  POST                    `/dictionaries`                                    יצירת Dictionary

  POST                    `/dictionaries/{key}/versions`                     יצירת גרסה

  PUT                     `/dictionaries/{key}/versions/{version}`           עדכון גרסת Draft

  POST                    `/dictionaries/{key}/versions/{version}/publish`   פרסום גרסה

  GET                     `/dictionaries`                                    רשימת Dictionaries

  GET                     `/dictionaries/{key}/versions`                     רשימת גרסאות

  DELETE                  `/dictionaries/{key}/versions/{version}`           ביטול או מחיקת גרסה
                                                                             בהתאם למדיניות
  --------------------------------------------------------------------------------------------------

## 10. Security

### 10.1 Client Security

-   ה-Gateway יהיה השירות היחיד שמורשה לתקשורת חיצונית.
-   תקשורת HTTPS בלבד.
-   אימות לקוח באמצעות Client Credentials או Mutual TLS.
-   לכל לקוח זהות והרשאות עצמאיות.
-   הפרדה בין נתונים של לקוחות שונים.
-   הגבלת גישה ל-Dictionaries לפי הרשאות.

### 10.2 Distribution Server

-   Authentication לכל בקשה.
-   Authorization לפי Client / Tenant.
-   Rate limiting.
-   הגבלת גודל קבצים.
-   אימות Checksum.
-   מניעת גישה לקבצים שלא פורסמו.
-   Audit Log לפעולות פרסום והפצה.

### 10.3 Internal Management

-   הרשאות לפי משתמש ותפקיד.
-   תיעוד פעולות.
-   הפרדה בין יצירה, עריכה ופרסום.
-   אימות והרשאה לפני פרסום גרסה.

## 11. Non-Functional Requirements

  Requirement                Target
  -------------------------- ------------------------------
  Maximum file size          10 MB
  Concurrent clients         Scalable
  Data format                Format agnostic
  Version support            Multiple concurrent versions
  TTL                        Per version
  Transport                  HTTPS
  Client connectivity        Outbound only
  Client external services   One Gateway
  Data integrity             SHA-256
  Local availability         Persistent cache
  Synchronization            Pull-based
  Update consistency         Atomic activation

### Performance

המערכת צריכה לספק מענה בזמן סביר גם עבור קבצים בגודל 10MB. יש להגדיר
יעדים מדידים במסגרת תכנון מפורט ובדיקות עומסים:

-   זמן קבלת Manifest.
-   זמן הורדת קובץ בגודל 10MB.
-   מספר בקשות מקבילות.
-   מספר לקוחות במקביל.
-   זמן מרגע פרסום עד שהתוכן זמין ללקוח.
-   התנהגות תחת עומס וכשלי רשת.

## 12. Error Handling & Reliability

כשל בהפצת עדכון לא יפגע במידע תקין שכבר זמין אצל הלקוח.

דרישות:

-   Retry עם Exponential Backoff.
-   Timeout לכל בקשה.
-   טיפול בכשלי רשת.
-   אימות תקינות לאחר הורדה.
-   מניעת החלפת גרסה תקינה בגרסה פגומה.
-   תמיכה ב-Rollback.
-   לוגים ומדדי ביצועים.
-   זיהוי גרסאות שפג תוקפן.
-   התאוששות לאחר Restart של Gateway.

## 13. Suggested Deployment Components

  Component              Responsibility
  ---------------------- --------------------------
  Management UI          ניהול Dictionaries
  Management API         ניהול ופרסום
  Internal Database      Metadata, הרשאות וגרסאות
  Object Storage         אחסון קבצים
  Distribution API       חשיפת API חיצוני
  CDN / Object Storage   הפצת קבצים
  Client OTA Gateway     סנכרון מול השרת
  Local Cache            אחסון מקומי לצרכנים

אין הכרח שכל רכיב ימומש כשירות עצמאי. ניתן להתחיל במימוש פשוט יותר
ולהפריד רכיבים בהתאם לצורך.

## 14. Open Design Decisions

לפני תחילת המימוש יש לקבל החלטות בנושאים הבאים:

1.  **Versioning:** האם גרסה היא מספרית, SemVer או מזהה חופשי?
2.  **Revision:** האם כל שינוי בתוכן יוצר Revision חדש תחת אותה Version?
3.  **Channels:** האם נדרש ב-MVP או שניתן לדחות?
4.  **TTL:** האם TTL מתחיל בזמן הפרסום או בזמן ההורדה?
5.  **Expiration:** האם גרסה שפג תוקפה נמחקת או נשארת זמינה לארכיון?
6.  **Subscriptions:** האם לקוח מקבל את כל ה-Dictionaries או רק את אלו
    שהוגדרו עבורו?
7.  **Synchronization:** האם הסנכרון מתבצע לפי Polling קבוע או גם לפי
    דרישה?
8.  **Storage:** האם תוכן נשמר כקובץ גנרי או במסד נתונים?
9.  **Availability:** מה קורה כאשר השרת החיצוני אינו זמין?
10. **Rollback:** מי רשאי לבצע Rollback והאם הוא מתבצע ברמת Dictionary
    או Channel?
11. **Revocation:** כיצד מבטלים גרסה שכבר הופצה ונמצאת ב-Cache של
    לקוחות?
12. **Client identity:** כיצד מזהים לקוח, סביבה או התקנה, וכיצד מנהלים
    רוטציה של credentials?

## 15. MVP Scope

### Must Have

-   מערכת ניהול פנימית.
-   יצירה והעלאת Dictionaries.
-   תמיכה בפורמטים גנריים.
-   תמיכה בקבצים עד 10MB.
-   ניהול מספר גרסאות לאותו Dictionary.
-   TTL עצמאי לכל גרסה.
-   פרסום לשרת הפצה חיצוני.
-   Distribution API.
-   Client OTA Gateway.
-   Pull-based synchronization.
-   Manifest.
-   Checksum validation.
-   Local persistent cache.
-   תמיכה במספר גרסאות פעילות במקביל.
-   שירות חיצוני יחיד בסביבת הלקוח.

### Future Enhancements

-   Channels.
-   Lazy Synchronization.
-   Delta Updates.
-   Compression.
-   Advanced Rollback.
-   Dashboard ו-Monitoring.
-   Canary / Staged Deployment.
-   מדיניות הפצה מורכבת לפי לקוח וסביבת עבודה.

## 16. Summary

המערכת היא פלטפורמת OTA גנרית להפצת Dictionaries וקונפיגורציות לסביבות
לקוח סגורות.

הארכיטקטורה מבוססת על שלושה חלקים:

1.  **Internal Management:** יצירה, ניהול ופרסום של תוכן.
2.  **External Distribution:** שרת הפצה מרכזי ונגיש.
3.  **Client OTA Gateway:** שירות יחיד בסביבת הלקוח שמושך עדכונים ומספק
    אותם לשירותים המקומיים.

עקרונות התכנון המרכזיים:

-   Pull-based architecture.
-   Generic Dictionary Storage.
-   Multi-Version Support.
-   Independent TTL.
-   Manifest-based Synchronization.
-   Content Integrity Validation.
-   Persistent Local Cache.
-   Single Outbound Gateway.

הפתרון צריך להיות מודולרי, מאובטח וניתן להרחבה, כך שבעתיד ניתן יהיה
להוסיף סוגי תוכן, מנגנוני הפצה ויכולות סנכרון בלי לשנות את הארכיטקטורה
הבסיסית.

------------------------------------------------------------------------

## Appendix: Key Architectural Distinctions

  Concept            Meaning
  ------------------ -------------------------------------------
  Dictionary         אוסף המידע המזוהה באמצעות Namespace ו-Key
  Version            גרסה לוגית של התוכן
  Revision           שינוי מסוים בתוכן תחת גרסה לוגית
  Channel            מסלול הפצה או קבוצת צרכנים
  TTL                משך תוקף התוכן
  Polling Interval   תדירות בדיקת עדכונים
  Manifest           תיאור הגרסאות והתוכן הזמינים ללקוח
  Gateway            הרכיב היחיד בסביבת הלקוח שמתקשר החוצה

הפרדה ברורה בין Version, Revision ו-Channel היא החלטה ארכיטקטונית חשובה
שתשפיע על תאימות לאחור, Rollback, הפצה מדורגת וניהול מספר צרכנים במקביל.
