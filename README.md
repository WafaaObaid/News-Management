<div align="center">

<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&amp;height=220&amp;color=0:211A35,100:7855B5&amp;text=News%20Management&amp;fontSize=45&amp;fontColor=F3E8FF&amp;animation=fadeIn&amp;fontAlignY=38&amp;desc=Create.%20Organize.%20Manage.&amp;descAlignY=62"/>
<img width="100%" alt="News Management — Create. Organize. Manage." src="https://capsule-render.vercel.app/api?type=waving&amp;height=220&amp;color=0:EDE9FE,100:C4B5FD&amp;text=News%20Management&amp;fontSize=45&amp;fontColor=4C1D95&amp;animation=fadeIn&amp;fontAlignY=38&amp;desc=Create.%20Organize.%20Manage.&amp;descAlignY=62"/>
</picture>

<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;size=20&amp;color=D8B4FE&amp;center=true&amp;vCenter=true&amp;width=600&amp;lines=Content+Management;Relational+Database+Design;PHP+Backend+Development"/>
<img alt="Content Management • Relational Database Design • PHP Backend Development" src="https://readme-typing-svg.demolab.com?font=Fira+Code&amp;size=20&amp;color=5B21B6&amp;center=true&amp;vCenter=true&amp;width=600&amp;lines=Content+Management;Relational+Database+Design;PHP+Backend+Development"/>
</picture>

![PHP](https://img.shields.io/badge/PHP-6D28D9?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-6941A5?style=for-the-badge&logo=mysql&logoColor=white)
![HTML](https://img.shields.io/badge/HTML5-5B21B6?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-6D28D9?style=for-the-badge&logo=css3&logoColor=white)

*Developed by Wafaa Obaid*

[Overview](#-project-overview) · [Features](#-core-features) · [Database](#-database-design) · [Setup](#-getting-started)

</div>

---

## ✦ Project Overview

An educational PHP and MySQL news management application for organizing articles and categories through a web dashboard. The project explores relational database design, session-based login, CRUD operations, image uploads and reversible deletion.

## ✦ Core Features

| Feature | Implementation |
| --- | --- |
| User accounts | Registration interface and session-based login with password verification |
| News management | Create, view and update articles |
| Categories | Create and browse categories; associate articles with categories |
| Image handling | Upload article images and replace existing image references |
| Soft deletion | Mark articles as deleted without removing their database records |
| Restoration | Restore deleted articles by resetting their deletion flag |
| Dashboard | Navigate between news and category management |

## ✦ Database Design

The included SQL export defines three related tables.

```mermaid
erDiagram
    users o|--o{ news : authors
    category o|--o{ news : classifies
    users {
        int id PK
        varchar name
        varchar email
        varchar password
        enum gender
    }
    category {
        int id PK
        varchar category_name
        enum category_kind
    }
    news {
        int id PK
        varchar title
        varchar category_name FK
        text content
        int user_id FK
        varchar image
        boolean deleted
    }
```

Articles reference users through user_id and categories through category_name. The schema allows nullable foreign-key fields. Category kinds are Sport, Policy, Economical and Other.

[View database schema](DatabaseProject/news_management.sql)

## ✦ Article Lifecycle

```mermaid
flowchart LR
    A[Create article] --> B[Active article]
    B --> C[Update article]
    C --> B
    B --> D[Mark deleted]
    D --> E[Restore article]
    E --> B
```

The deleted column records whether an article is active or soft-deleted.

## ✦ Technical Toolkit

| Layer | Technology |
| --- | --- |
| Backend | PHP, mysqli, sessions |
| Database | MySQL-compatible SQL |
| Frontend | HTML and CSS |
| Storage | Local uploads directory |

## ✦ Project Structure

```text
DatabaseProject/
├── login_ui.php
├── login_logic.php
├── createAcc_ui.php
├── createAcc_logic.php
├── dashbordUI.php
├── addNews.php
├── add_news_logic.php
├── view_news.php
├── updateNews_ui.php
├── updateNews_logic.php
├── Deleted_News.php
├── deletedNews.php
├── restoreNews.php
├── addCategory_ui.php
├── addCategory_logic.php
├── view_category.php
├── connectionToDatabase.php
├── news_management.sql
├── image/
└── uploads/
```

CSS files are stored alongside the corresponding PHP pages.

## ✦ Getting Started

Requirements: PHP with mysqli enabled and a local MySQL-compatible database server.

1. Clone or download the repository.
2. Create a local database and import the schema from DatabaseProject/news_management.sql. Review the export first and avoid importing existing account data into a shared environment.
3. Configure your local database connection in DatabaseProject/connectionToDatabase.php.
4. Ensure the uploads directory is writable.
5. Start a local development server from the repository root:

```bash
php -S localhost:8000 -t DatabaseProject
```

Open http://localhost:8000/login_ui.php and create a local test account using the registration interface.

## ✦ Future Improvements

- [ ] Use prepared SQL statements and validate user input
- [ ] Enforce authentication and authorization consistently across write operations
- [ ] Validate uploaded file types and sizes; prevent execution of uploaded files
- [ ] Add CSRF protection and use POST for state-changing actions
- [ ] Move database credentials into environment configuration
- [ ] Normalize filename casing for Linux compatibility and add automated tests

This is a learning project, not a production-ready publishing system. Do not expose it publicly or use real account data before addressing these limitations.

## ✦ Skills Demonstrated

`PHP` · `SQL` · `Relational Database Design` · `CRUD` · `Session Management` · `File Uploads` · `Soft Deletion`

---

<div align="center">

## ✦ Author

**Wafaa Obaid**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-6D28D9?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/wafaa-obaid/)
[![Portfolio](https://img.shields.io/badge/Portfolio-6941A5?style=for-the-badge)](https://wafaaobaid.github.io/portfolio/)
[![GitHub](https://img.shields.io/badge/GitHub-4C1D95?style=for-the-badge&logo=github&logoColor=white)](https://github.com/WafaaObaid)

*Turning information into organized experiences.*

<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&amp;color=0:211A35,100:7855B5&amp;height=90&amp;section=footer"/>
<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:EDE9FE,100:A78BFA&amp;height=90&amp;section=footer"/>
</picture>

</div>
