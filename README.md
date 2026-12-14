# E-commerce Backend

Laravel REST API for an e-commerce storefront and administration interface. The separate [React frontend](https://github.com/SaudipJana/ecommerce-frontend) consumes these endpoints.

![Laravel](https://img.shields.io/badge/Laravel-12-FF2D20)
![PHP](https://img.shields.io/badge/PHP-8.2%2B-777BB4)
![Sanctum](https://img.shields.io/badge/Auth-Sanctum-3159cb)

## Capabilities

- Customer registration, sign-in, account profile and order history.
- Public catalog endpoints for products, categories, brands, featured items and latest products.
- Administrative category, brand, product, product-image and order management.
- Shipping charge and shipping settings endpoints.
- Laravel Sanctum authentication and separate customer/admin role middleware.
- Stripe payment-intent endpoint and image processing dependencies.

## Architecture

The route declarations in `routes/api.php` connect public and authenticated endpoints to customer and admin controllers. Models and migrations provide the database layer.

```text
React frontend → Laravel API → Controllers / role middleware → Database
                          └→ Stripe payment integration
```

## Requirements

PHP 8.2+, Composer, supported PHP database extensions and a database configured in Laravel. Node.js and npm are required if building the bundled Vite assets.

## Local setup

```bash
git clone https://github.com/SaudipJana/ecommerce-backend.git
cd ecommerce-backend
composer install
```

Copy `.env.example` to `.env` (on PowerShell use `Copy-Item .env.example .env`; on macOS/Linux use `cp .env.example .env`). Configure your database in `.env`. For SQLite, ensure the configured database file exists. Review the seeder before running it, and never use development credentials in production.

```bash
php artisan key:generate
php artisan migrate
php artisan serve
```

The usual local API base is `http://127.0.0.1:8000/api`. For payment experiments, set `STRIPE_SECRET_KEY` to your own Stripe test-mode secret in the backend environment. Never commit secrets.

## API overview

| Access | Representative routes (under /api) |
| --- | --- |
| Public | GET /get-products, /get-product/{id}, /get-categories, /get-brands |
| Public authentication | POST /register, /login, /admin/login |
| Authenticated customer | POST /save-order, /create-payment-intent, /update-profile; GET /get-orders |
| Authenticated admin | Resource routes /categories, /brands, /products; GET /orders; POST /orders/update/{id}, /save-shipping |

Use `php artisan route:list --path=api` to inspect the complete route list and HTTP methods.

## Development checks

```bash
php artisan test
vendor/bin/pint --test
```

These are available development commands, not verified test results. Before any public deployment, review authorization, payment integrity and webhook handling, upload validation, secrets, CORS and database configuration. This project is not presented as a production-ready payment system.

[Frontend repository](https://github.com/SaudipJana/ecommerce-frontend) · [Developer profile](https://github.com/SaudipJana)
