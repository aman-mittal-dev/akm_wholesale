# Wholesale Shop Management (Django + PostgreSQL)

A complete wholesale shop management system with items, customers, orders, billing (PDF), authentication, and a dashboard with charts.

## Features
- Items: add/update/delete/list
- Customers: add/update/delete/list
- Orders: create/update/delete/view with history
- PDF bill per order (xhtml2pdf)
- Authentication (login/logout)
- Dashboard: total sales/customers/stock + Chart.js line chart
- Bootstrap UI
- Suppliers & purchase management (incoming stock with invoices)
- Stock alerts, payment tracking, discounts/taxes on line items

## Tech
- Django 5
- PostgreSQL (psycopg2-binary)
- xhtml2pdf
- Chart.js (CDN)

## Setup
1) Create and activate venv, then install deps:
```bash
python -m venv .venv
.venv\\Scripts\\activate
pip install -r requirements.txt
```

2) Configure environment (optional for PostgreSQL). Create a `.env` file:
```
DJANGO_SECRET_KEY=change-me
DEBUG=1
ALLOWED_HOSTS=127.0.0.1,localhost
POSTGRES_NAME=your_db_name
POSTGRES_USER=your_db_user
POSTGRES_PASSWORD=your_db_password
POSTGRES_HOST=127.0.0.1
POSTGRES_PORT=5432
```
If `POSTGRES_NAME` is not set, the app uses SQLite for quick start.

3) Migrate and create a superuser:
```bash
python manage.py migrate
python manage.py createsuperuser
```

4) Run:
```bash
python manage.py runserver
```

5) Log in at `/accounts/login/`. Admin at `/admin/`.

## Purchases & Inventory
- Suppliers: manage supplier list (photo/contact info) under `Suppliers`.
- Purchases: record incoming stock with invoice image; stock levels auto-increase and adjust on edit/delete.
- Dashboard shows low stock, stock added this month, and top suppliers by quantity.
- Order items support discount/tax. Bills track payment status, due date, and amount paid.

## Notes
- When editing orders, stock levels are adjusted accordingly.
- Same for purchases: updating/deleting entries adjusts stock to keep inventory correct.
- The PDF invoice uses `templates/orders/bill_pdf.html`.
- Static files use CDN; you can add local assets under `static/`.


# akm_wholesale
