# MinuTrack — Multi-Branch POS & Inventory Management System

![PHP](https://img.shields.io/badge/PHP-8.1%2B-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL%20%2F%20MariaDB-PDO-4479A1?logo=mysql&logoColor=white)
![No framework](https://img.shields.io/badge/framework-none%20(plain%20PHP)-F59E0B)
![XAMPP](https://img.shields.io/badge/local-XAMPP-FB7A24?logo=xampp&logoColor=white)
![Capstone](https://img.shields.io/badge/project-team%20capstone-0EA5E9)

MinuTrack is a web-based point-of-sale and inventory management system for a multi-branch burger
restaurant franchise, built as a team capstone project. It runs on Apache + PHP 8 + MySQL/MariaDB
with **no framework, no Composer and no build step**, and works both on local XAMPP and on shared
PHP hosting. It covers the full business day — cashier POS and receipts, shifts and X/Z readings,
products and recipes with automatic ingredient deduction, stock and supplier deliveries, physical
counts, multi-branch access control, reports with Excel export, an optional AI assistant, and
database backup/restore.

> **Project context:** Team capstone project (BSIT). This public repository is the shared capstone
> codebase, with the complete 35-table schema, architecture documentation and deployment guide.

## Screenshots

| POS checkout | Owner dashboard | Sign in |
| --- | --- | --- |
| ![POS checkout](docs/screenshots/minute-pos.jpg) | ![Owner dashboard](docs/screenshots/minute-dashboard.jpg) | ![Login screen](docs/screenshots/minute-login.jpg) |

> Screenshots use demo data and generic account names — no real staff or customer information is shown.

## Features

- **POS & checkout** — product grid with search and categories, order summary, quantity controls,
  cash received/change, and complete-order flow with receipt support.
- **Shifts & readings** — cashier shift start, X-reading and Z-reading, and transaction history.
- **Products & recipes** — products, categories, prices, images and recipe-linked ingredients
  that are deducted automatically per sale.
- **Inventory** — stock levels per branch, deliveries, suppliers, physical counts, low-stock
  alerts and stock-movement history.
- **Reports & analytics** — owner analytics dashboard, sales and inventory reports, branch
  comparison, and Excel export.
- **Multi-branch data scoping** — every user belongs to a branch; the System Owner can switch
  between branch views while other roles stay scoped to their own branch.
- **Role-based access control (RBAC)** — permissions are stored in the database
  (`permissions`, `role_permissions`) and enforced on every page; roles include System Owner
  (`admin`), Store Manager (`manager`), Branch Owner (`branch_owner`) and Cashier (`cashier`).
- **Optional AI assistant** — a permission-gated chat widget (`reports_view`) backed by the Groq
  API; the rest of the system works normally without an API key.
- **Backup & archive** — database backup/restore tooling, automatic backups and archive tools
  for the System Owner.
- **Security hardening** — PDO prepared statements, CSRF tokens, login rate limiting, hardened
  session cookies, security headers (CSP, `X-Frame-Options`, `X-Content-Type-Options`, referrer
  policy) and `.htaccess` deny rules for dotfiles, SQL dumps, migrations, docs and backups.

## Tech stack

| Layer | Technology |
|---|---|
| Language | PHP 8.1+ (developed and tested on PHP 8.2) |
| Database | MySQL 8.0+ / MariaDB 10.4+ via PDO (`database_pos_system.sql`, 35 tables) |
| Frontend | HTML5, CSS3, vanilla JavaScript (no framework, no CDN dependency beyond fonts/icons) |
| Local server | XAMPP (Apache + MySQL) or PHP's built-in server |
| Production | Any Apache + PHP + MySQL shared host or VPS with HTTPS (see [DEPLOYMENT.md](DEPLOYMENT.md)) |
| Optional | Groq API key for the AI assistant |

## Getting started (XAMPP)

### 1. Prerequisites

- [XAMPP](https://www.apachefriends.org/download.html) 8.x with Apache, PHP 8.1+ and MySQL/MariaDB
- Git (or download the repository as a ZIP)
- A modern browser (Chrome, Edge, Firefox or Safari)

### 2. Put the project in a folder named `minute1`

The app uses path-only URLs under `/minute1/` (stylesheets, redirects, logo, product images,
AI endpoint). The folder **must** be named `minute1`.

```bash
cd C:\xampp\htdocs
git clone https://github.com/gamalojoshua123-design/MinuTrack.git minute1
```

Start **Apache** and **MySQL** from the XAMPP Control Panel.

### 3. Create and import the database

1. Create a database named `pos_system` with collation `utf8mb4_general_ci`.
2. Import **`database_pos_system.sql`** from the project root (phpMyAdmin → Import, or
   `mysql -u root pos_system < database_pos_system.sql`).
3. Confirm that **35 tables** were created, including `users`, `roles`, `role_permissions`,
   `branches`, `products`, `orders` and `inventory`.

> Use `database_pos_system.sql` only. It already contains the changes from all migrations, so do
> **not** run anything in `migrations/` after importing. Ignore the older `pos_system (2).sql`
> dump — it predates RBAC and login rate limiting.

### 4. Create your `.env`

Copy `.env.example` to `.env` in the project root and fill in your local values:

```ini
DB_HOST=localhost
DB_NAME=pos_system
DB_USER=root
DB_PASS=
GROQ_API_KEY=your_groq_api_key_here
```

- Default XAMPP MySQL uses `root` with an empty password (`DB_PASS=`).
- `GROQ_API_KEY` is optional — leave it blank and everything except the AI assistant works.
- `.env` is git-ignored. Never commit real credentials or API keys.

### 5. Run the app

Open **http://localhost/minute1/** and sign in with an existing account from the `users` table
(contact the project team for the capstone account passwords), or create an administrator account
by inserting a row with a bcrypt hash generated by PHP's `password_hash()`:

```php
<?php
echo password_hash('choose-a-strong-password', PASSWORD_DEFAULT), PHP_EOL;
```

Store that hash in `users.password` — plain-text passwords will not work. Change all seeded
passwords before any real deployment.

## Roles & permissions

| Role | Scope |
|---|---|
| `admin` (System Owner) | Full access to every module and every branch; can switch branch views and assign any role. |
| `manager` (Store Manager) | Branch operations, products, inventory, staff/cashier management, reports, AI assistant and backup tools for the assigned branch. |
| `branch_owner` | Views and manages the data of their own branch. |
| `cashier` | POS terminal, dashboard, products view, stock view, own transactions, shifts and X/Z readings. |

Authorization is permission-based rather than hard-coded role checks. The permission catalog lives
in `includes/permission_catalog.php`, the defaults in `includes/role_permission_matrix.php`, and
runtime checks in `includes/rbac.php` (`hasPermission()`). Non-owner roles can only create cashier
accounts.

## Project structure

```text
admin/             Owner dashboard, branches, users, roles, reports, branch comparison
ai/                AI assistant helper + Groq-backed chat endpoint
api/               Internal JSON/AJAX endpoints
assets/            CSS, JavaScript, images and product uploads
auth/              Login, logout, welcome and unauthorized pages
cashier/           POS terminal, receipts, shifts, X/Z readings, transactions
docs/              Architecture document, diagrams and hardening notes
includes/          Shared core: DB connection, auth, RBAC, layout, helpers
inventory/         Stock levels, suppliers, deliveries, physical counts
migrations/        Forward-only development history (not needed after schema import)
products/          Products, categories, prices and recipes
reports/           Role-aware reports and Excel export
tools/             Backup, restore and archive utilities
users/             User management
bootstrap.php      Single composition root loaded by every page
config.php         .env loader, DB constants, security headers, session hardening
database_pos_system.sql  Complete current schema + capstone dataset (35 tables)
```

Every page loads `bootstrap.php`, which wires `config.php` → `includes/db_connect.php` →
`includes/auth.php` (including `rbac.php`) → `includes/functions.php`. Root-level files such as
`pos.php`, `products.php` and `inventory.php` are redirect shims kept for old links; real code
lives in the feature directories above.

## Architecture & documentation

- [`docs/Minute-Burger-POS-Architecture.md`](docs/Minute-Burger-POS-Architecture.md) — full software
  architecture document: context, requirements, RBAC layers, branch scoping, request lifecycle,
  sale flow, data model and architecture decision records.
- [`docs/architecture.svg`](docs/architecture.svg) — system architecture diagram.
- [`DEPLOYMENT.md`](DEPLOYMENT.md) — production deployment guide for Apache/cPanel/shared hosting,
  HTTPS, file permissions, `.htaccess` rules and a verification checklist.
- [`readme.txt`](readme.txt) — original step-by-step XAMPP deployment notes.

### Architecture at a glance

- **No framework** — direct PHP page routing with one shared bootstrap chain.
- **PDO + prepared statements** across all database access.
- **RBAC** — permission catalog + role-permission matrix + session-cached effective permissions
  refreshed from the database.
- **Shared-schema multi-tenancy** — branch scoping through `getCurrentBranchId()` and the owner's
  "view as branch" override.
- **Hardened configuration** — CSP/security headers and session settings are centralized in
  `config.php`; Apache `.htaccess` denies direct access to `.env`, `*.sql`, `migrations/`, `docs/`
  and backup folders.

## Deployment

GitHub Pages cannot host MinuTrack because it serves static files only. Deploy the code to any
Apache + PHP 8.1+ + MySQL/MariaDB host with HTTPS, upload the files into a folder named
`minute1/`, import `database_pos_system.sql`, and create `.env` on the server. Ensure
`assets/images/products/` and `tools/backups/` are writable by PHP.

See **[DEPLOYMENT.md](DEPLOYMENT.md)** for the complete step-by-step guide and post-deploy
verification checklist.

## Security & repository notes

- This is an **academic capstone repository** shared for learning and evaluation. The bundled SQL
  dump is provided for setup only; replace all account passwords and any API key before using the
  system for real business data.
- `.env`, real API keys and database backups are never meant to be committed. If you fork or reuse
  this project, rotate your credentials and keep your own `.env` out of version control.
- `.htaccess` blocks downloads of SQL dumps, `.env`, logs, docs and backup directories on Apache.
  On Nginx, configure equivalent deny rules.
- No default passwords are documented here. If you clone the capstone dataset, treat the existing
  accounts as demo accounts and reset them immediately.
