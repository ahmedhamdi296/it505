# مخطط قاعدة البيانات ERD

يوضح المخطط التالي العلاقة بين جدول الأقسام وجدول الموظفين في قاعدة البيانات، بصياغة مرئية بسيطة وتقليدية:

![ERD - HR System](erd/erd-hr-system.svg?v=classic)

الصورة السابقة هي النسخة SVG التقليدية، وتحتها ما يزال تمثيل Mermaid النصي كمرجع سريع.

```mermaid
erDiagram
    DEPARTMENT ||--o{ EMPLOYEE : يحتوي

    DEPARTMENT {
        int المعرف / ID PK
        string الكود / Code
        string اسم_القسم / Department Name
        date تاريخ_الإنشاء / Created At
    }

    EMPLOYEE {
        int المعرف / ID PK
        string الكود / Code
        string الاسم_الكامل / Full Name
        date تاريخ_التعيين / Hire Date
        int معرّف_القسم / Department ID FK
    }
```
