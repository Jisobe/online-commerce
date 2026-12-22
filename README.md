# Buy-it: A Django Storefront and PostgreSQL Database

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-4.0-092E20?logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white)
![Status: no longer maintained](https://img.shields.io/badge/status-no%20longer%20maintained-lightgrey)

> [!NOTE]
> **Archived student work, March 2022.** This repo is no longer maintained. I'm keeping it as it was, rough edges included, to show where I started. See [Looking back](#looking-back) for what I'd do differently today.

Buy-it is an online store you can browse by category. You can look at products and add them to a cart. I built it as one of my first full-stack projects at [Code Platoon](https://www.codeplatoon.org/). It has two parts:

- **A Django website** that renders the store from server-side data and saves the cart to CSV files.
- **A PostgreSQL database**, written in raw SQL, that models customers, addresses, products, categories and orders.

The two parts are separate. The website does not read from the database.

![Buy-it categories page](screenshots/categories.png)

## Tour

| Browse a category | View a product |
| :---: | :---: |
| ![Products in the Apparel category](screenshots/category-products.png) | ![Product page for sweatpants](screenshots/product-details.png) |
| **Add it to the cart** | **Review the cart** |
| ![Confirmation that a basketball was added](screenshots/added-to-cart.png) | ![Cart listing every item added](screenshots/cart.png) |

## Features

- **Six product categories** with 16 products, from a nonstick skillet to a Steely Dan record.
- **Product pages** with a photo, a description, a price and an "Add to cart" link.
- **A cart that persists.** Items are written to a CSV file, so they're still there after the server restarts.
- **Bootstrap styling**, with a navbar and image carousels on the home and category pages.
- **Data from the server.** Products and categories are loaded from CSV files, not hardcoded in the HTML.

## Run it locally

You need Python 3.8 to 3.10 (the versions Django 4.0 supports).

```bash
cd website
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py runserver
```

Then open <http://127.0.0.1:8000/shopping/>.

## How the website works

```mermaid
flowchart LR
    B[Browser] --> V[Django views]
    V --> S[Store model]
    S -- reads --> C[(categories.csv<br/>products.csv)]
    S -- reads and writes --> K[(cart.csv)]
    V --> T[HTML templates<br/>and Bootstrap]
    T --> B
```

When the server starts, the `Store` class in [`models.py`](website/shopping_app/models.py) loads every category, product and cart item from `website/data/`. Adding an item to the cart appends it to the list in memory and writes the whole list back to `cart.csv`.

| URL | Page |
| --- | --- |
| `/shopping/` | Home |
| `/shopping/categories/` | All categories |
| `/shopping/categories/<category>/` | Products in one category |
| `/shopping/categories/<category>/<product>/` | Product details |
| `/shopping/add_to_cart/<product>/<price>/` | Adds a product to the cart |
| `/shopping/cart/` | Cart |
| `/shopping/about/` | About |

## The database

The schema has seven tables. Two of them are join tables: `customer_addresses` lets a customer have many addresses, and `product_orders` lets an order contain many products.

```mermaid
erDiagram
    customers ||--o{ customer_addresses : has
    addresses ||--o{ customer_addresses : has
    customers ||--o{ orders : places
    addresses ||--o{ orders : "ships to"
    categories ||--o{ products : contains
    products ||--o{ product_orders : "appears in"
    orders ||--o{ product_orders : contains
```

To load the schema and seed data and run the sample queries:

```bash
createdb online_commerce
psql -d online_commerce -f database/schema.sql
psql -d online_commerce -f database/seeds.sql
psql -d online_commerce -f database/queries.sql
```

[`queries.sql`](database/queries.sql) answers four questions:

1. Which customers have a Gmail address?
2. What are the shipping addresses for orders placed in 2020?
3. Which products are in a Kitchen category?
4. What did Bugs Bunny order, and how much did it cost?

## Project structure

```text
online-commerce/
├── database/          # schema.sql, seeds.sql, queries.sql, planning notes
├── screenshots/       # Images used in this README
└── website/
    ├── ecommerce_site/   # Django settings and root URLs
    ├── shopping_app/     # Models, views, templates, CSS, product images
    └── data/             # CSV files for products, categories and the cart
```

## Looking back

This was an early project, and there's a lot I would do differently now:

- **Connect the two parts.** The website should use the PostgreSQL database through Django models, not CSV files.
- **Give each visitor their own cart.** Right now everyone shares one cart. A cart tied to a session or a user would fix that.
- **Do more with the cart.** It should combine quantities, show a total and let you remove items.
- **Make it ready to deploy.** That means taking the secret key out of the code, turning off debug mode and adding tests.
