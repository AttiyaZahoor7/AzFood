# AzFood — Restaurant Website (PHP & MySQL)

AzFood is a restaurant website project with a PHP backend and a MySQL database. It includes a customer-facing menu and ordering experience, table reservation requests, contact messages, newsletter subscriptions, and an administrator dashboard.

## Features

- Responsive restaurant website frontend
- Shopping cart and checkout
- Server-side menu item and price validation
- Order and order-item storage using database transactions
- Table reservation requests
- Contact form submissions
- Newsletter subscriptions
- Admin authentication with PHP password hashing
- Admin dashboard for orders, reservations, messages, and subscribers
- MySQL schema and sample menu/category data

## Tech stack

- PHP 8.0+
- MySQL / MariaDB
- PDO (database access)
- HTML, CSS, JavaScript, Bootstrap
- XAMPP for local development

## Run locally with XAMPP

1. Install and open XAMPP.
2. Start **Apache** and **MySQL**.
3. Copy this `AzFood` folder into `C:\xampp\htdocs\`.
4. Open phpMyAdmin at <http://localhost/phpmyadmin>.
5. Import `database/sarab_restaurant.sql`.
6. The database name is intentionally retained as **`sarab_restaurant`**. The connection settings are in `config/database.php` (default XAMPP: host `127.0.0.1`, user `root`, blank password).
7. Visit <http://localhost/AzFood/>.
8. Create the first administrator at <http://localhost/AzFood/admin/setup.php>, then sign in at <http://localhost/AzFood/admin/login.php>.

For full setup details, see [`INSTALLATION.txt`](INSTALLATION.txt).

## Important notes

- The SQL filename and MySQL database name remain `sarab_restaurant` by request; they are not branding labels and do not need to match the website name.
- The visible contact email `hello@azfood.com` is a placeholder. Replace it with an email address you own before publishing.
- No payment gateway or automatic email delivery is configured. Orders are stored as pending and can be managed from the admin dashboard.
- Before production deployment, add/verify HTTPS, CSRF protection, rate limiting, secure environment-based credentials, backups, and production error logging.
- Do not upload real customer information, passwords, or production credentials to a public repository.

## Original design credit

The original visual template assets/design were supplied in the Sarab restaurant template package by Bestwpware and distributed by ThemeWagon. This repository rebrands the project as AzFood and adds/uses the PHP + MySQL backend. Refer to the original template's license and attribution requirements before redistributing the design assets.
