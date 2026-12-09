# Bakery Inventory Management System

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
