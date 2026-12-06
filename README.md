# University Library Management System

An online library for a university. Students and staff can search the catalogue, borrow and return books, and see availability in real time, while librarians manage members, books and loans from their own dashboard.

Built as a university project and kept as the most complete thing I have shipped so far: authentication, roles, database design and a working interface.

## Features

- Two roles — student and librarian — each with its own dashboard (`access_denied.php` guards the restricted pages)
- Catalogue search with live availability
- Issue and return books; librarians see what is out and overdue
- Member management for librarians
- Captcha-protected login (`generatecaptcha.php`)
- Password change flow
- About and contact pages

## Stack

- **Backend:** PHP
- **Database:** MySQL — full schema in `eb_lms.sql`
- **Frontend:** HTML, CSS, JavaScript

## Getting started

1. Install XAMPP (or any Apache + PHP + MySQL stack) and start Apache and MySQL.
2. Clone the repo into the web root:

   ```bash
   cd /path/to/xampp/htdocs
   git clone https://github.com/rezwanahamed257-ctrl/university-library-management-system.git
   ```

3. Create a database and import the schema: in phpMyAdmin, choose Import and select `eb_lms.sql`.
4. Open `dbcon.php` and set your MySQL host, user, password and database name.
5. Visit `http://localhost/university-library-management-system`.

## Project layout

```
index.php           landing page and login
librarian/          librarian dashboard
LMS/                application pages and assets
dbcon.php           database connection
eb_lms.sql          database schema and seed data
generatecaptcha.php captcha for the login form
css/ js/ font/      front-end assets
PPTs/               project presentation
PROJECT REPORT/     written report
```

## License

MIT — see [LICENSE](LICENSE).
