# Bakery Inventory Management System

![PHP](https://img.shields.io/badge/PHP-8.2+-777BB4?style=flat-square&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-12-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![Vue](https://img.shields.io/badge/Vue-3-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Inertia.js](https://img.shields.io/badge/Inertia.js-v2-9553E9?style=flat-square&logo=inertia&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Heroku](https://img.shields.io/badge/Heroku-430098?style=flat-square&logo=heroku&logoColor=white)

Full-stack web application for managing bakery inventory, stock movements, and point-of-sale transactions. Built with Laravel 12, Vue 3, Inertia.js, TypeScript, Tailwind CSS, and PostgreSQL.

**Live Demo:** https://bakery-inventory-672533f7c94c.herokuapp.com

## Demo Accounts

| Role | Email | Password |
| :--- | :--- | :--- |
| Admin | `admin@bakery.test` | `password123` |
| Kasir | `kasir@bakery.test` | `password123` |
| Karyawan | `karyawan@bakery.test` | `password123` |

## Features

- **Role-Based Access Control** — Separate workflows and dashboards for Admin, Kasir (Cashier), and Karyawan (Staff), with two-factor authentication via Laravel Fortify.
- **Inventory & Category Management** — Product CRUD with SKU tracking, purchase/selling prices, category filtering, search, and pagination.
- **Stock Tracking** — Record stock-in and stock-out movements (purchases, adjustments, returns) with activity notes and history.
- **Point of Sale (POS)** — Interactive cart with real-time totals, discount and change calculation, multiple payment methods, invoice view, and automatic stock deduction.
- **Role-Specific Dashboards** — Business metrics, revenue summaries, top-selling products, and recent stock/transaction activity tailored to each role.

## Tech Stack

- **Backend:** Laravel 12, PHP 8.2+, Laravel Fortify, Inertia.js
- **Frontend:** Vue 3 (Composition API), TypeScript, Tailwind CSS v4, Reka UI / shadcn-vue, Vite
- **Database:** PostgreSQL
- **Deployment:** Heroku & Heroku Postgres

## Local Setup

### Prerequisites

- PHP >= 8.2 (with `pdo_pgsql`)
- Composer
- Node.js >= 18 & npm
- PostgreSQL

### Installation

```bash
git clone https://github.com/kevinaqila/bakery-inventory.git
cd bakery-inventory

composer install
npm install

cp .env.example .env
php artisan key:generate
```

Configure your database credentials in `.env`:

```env
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=db_bakery_inventory
DB_USERNAME=postgres
DB_PASSWORD=your_password
```

Run migrations, seed demo data, and start the dev servers:

```bash
php artisan migrate --seed
composer run dev
```

The app will be available at `http://localhost:8000`.

## Running Tests

```bash
php artisan test
```

## License

MIT
