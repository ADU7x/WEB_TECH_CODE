# Daily News

Daily News is an existing PHP news website adapted to **CodeIgniter 4**. The CI4 app runs in this project folder, keeps the original MySQL/MariaDB tables, and serves the existing public and admin pages through CI4 routes.

## Features

- Browse published articles and categories, search article titles, summaries, and content, and open article details.
- Sign in as an administrator. If the `admins` table is empty, the login page offers first-admin setup.
- Create, edit, publish, save as draft, and delete articles.
- Upload optional JPG, PNG, or WebP article images up to 5 MB. Replaced or deleted generated images are cleaned up when unused.
- Protect admin pages with session authentication and state-changing forms with CSRF protection.
- Check the database connection at `test_db.php`.

## Pages and legacy URLs

These existing URLs are handled by CodeIgniter routes; separate legacy PHP page implementations are not needed.

| Page | URL |
| --- | --- |
| Home | `http://localhost/news_xamp/` |
| Categories | `http://localhost/news_xamp/category.php` |
| Search | `http://localhost/news_xamp/searchpage.php` |
| Article detail | `http://localhost/news_xamp/singlearticle.php?id=1` |
| Admin login | `http://localhost/news_xamp/login.php` |
| Admin dashboard | `http://localhost/news_xamp/admin.dash.php` |
| Database check | `http://localhost/news_xamp/test_db.php` |

## Project structure

- `app/Config/Routes.php` maps the existing URLs to CI4 controllers.
- `app/Controllers/` handles public news pages and admin requests.
- `app/Models/` reads and writes the existing `articles` and `admins` tables.
- `app/Views/` contains the public pages, admin forms, and shared layout.
- `app/Filters/AdminAuth.php` protects administrator routes.
- `style.css` and `images/` retain the site's simple presentation and image assets.
- `database.sql` documents the schema for a **new, empty** local database.
- `.env.example` is the local configuration template. Keep the real `.env` private.

## Run with XAMPP

1. Put the project at `C:\xampp\htdocs\news_xamp` and start Apache and MySQL/MariaDB.
2. Copy `.env.example` to `.env`. Set the database host, name, username, and password for your local XAMPP database.
3. Use the existing `daily_news_db` database if it contains your news data. **Do not import `database.sql` into a database that already has your tables or records.**
4. If `vendor/` is missing, run `composer install` from this folder.
5. Ensure Apache can write to `images/` and the CI4 `writable/` folders.
6. Open [http://localhost/news_xamp/](http://localhost/news_xamp/).

Requirements: PHP 8.2 or newer with `intl`, `mysqli`, and `fileinfo`, Composer 2, and XAMPP Apache/MySQL or a compatible MySQL/MariaDB setup.

## Data and configuration

The application uses the existing `articles` and `admins` tables directly. It does not create, drop, migrate, or seed those tables at startup. Keep local credentials, database exports, and administrator credentials out of submitted project files. The first-admin setup form is available only while the `admins` table is empty.

The original basic layout and navigation are retained. This project is configured for a local XAMPP development site and is not hardened for public production hosting.
