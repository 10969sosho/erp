# Purchasing and inventory ERP

The [Next.js workspace](frontend/src/components/resource-workspace.tsx) connects buyers, warehouse staff, and finance teams to a [Laravel API](backend/app/Http/Controllers/Api/).

## Automated checks

The backend suite runs against in-memory SQLite. The frontend job checks ESLint and the production build. See the [workflow](.github/workflows/quality.yml) for the commands.

## Ten delivered, eight accepted

A warehouse receives ten units. Two fail inspection. Posting all ten would overstate available stock, so the receipt records both quantities and only eight enter inventory. Those eight count toward the purchase order. The supplier can still deliver two replacements. Posting rechecks the remaining quantity inside the transaction, even if another receipt was drafted earlier.

| Step | What to inspect |
| --- | --- |
| Order | [Purchasing flow](backend/tests/Feature/PurchasingFlowTest.php) |
| Receive | [Receiving controller](backend/app/Http/Controllers/Api/ReceivingController.php) |
| Inspect and post | [Receiving scenarios](backend/tests/Feature/ReceivingInventoryTest.php) check that eight units enter stock and that a receipt for eleven against an order for ten gets HTTP 422. |
| Review the ledger | [Posting service](backend/app/Services/AccountingPostingService.php) and [accounting periods](backend/tests/Feature/PostingAndPeriodTest.php) |

The [feature suite](backend/tests/Feature/) also covers sales, payables, receivables, and access controls.

## Local setup

Start from a fresh clone with PHP 8.5 and Composer. Use an isolated development database.

```sh
cd backend
cp .env.example .env
composer install
php artisan key:generate
```

Create an empty MySQL database and set the DB_* values in `.env`.

```sh
php artisan migrate
php artisan serve --host=127.0.0.1
```

In a second terminal, run `cd frontend && pnpm install --frozen-lockfile && pnpm dev` from the repository root. The client defaults to `http://127.0.0.1:8000/api`.
