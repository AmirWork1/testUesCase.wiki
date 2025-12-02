
```mermaid
usecaseDiagram
    actor "עובד סוציאלי" as SW
    actor "מדריך" as Guide
    actor "מטפל" as Therapist
    actor "מנהל רווחה" as Manager

    package "מערכת ניהול נוער בסיכון" {
        usecase "התחברות למערכת" as UC1
        usecase "פתיחת תיק נער" as UC2
        usecase "עדכון סטטוס (סיכון/יציב)" as UC3
        usecase "הזנת דיווח שוטף" as UC4
        usecase "כתיבת הערה טיפולית" as UC5
        usecase "הפקת דוחות ודשבורד" as UC6
    }

    SW --> UC1
    SW --> UC2
    SW --> UC3
    Guide --> UC1
    Guide --> UC4
    Therapist --> UC1
    Therapist --> UC5
    Manager --> UC1
    Manager --> UC6
    Manager --> UC3
```