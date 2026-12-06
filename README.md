# White Store

A small online store front. Visitors browse products and order through WhatsApp. The owner logs in to add and delete products.

**Live demo:** https://white-store-gamma.vercel.app

## What it does

- **Home page** with a hero, a "Why choose us" section and contact details.
- **Products page** (`products.html`) loads the products from a Supabase table, newest first. Each card shows the name, price in EGP, category and description. "Buy Now" opens a WhatsApp chat with the product name filled in.
- **Login page** (`login.html`) signs the owner in with Supabase email and password.
- **Admin page** (`admin.html`) is only for a signed-in user. It adds a product (name and price are required, image optional, uploaded to Supabase Storage) and deletes products.
- Shows a message while loading, when there are no products, and when the request fails.

## Built with

HTML, CSS, JavaScript (ES modules), Supabase (database, auth, storage), Bootstrap CSS on the login and admin pages, Font Awesome.

## Run it locally

The page uses ES modules, so open it through a local server, not by double-clicking the file.

```bash
git clone https://github.com/abdalrahman13/White-Store.git
cd White-Store
python -m http.server 8000
```

Then open http://localhost:8000.

The Supabase project URL and public key are in `js/supabaseClient.js`. To use your own project, replace them and create a `products` table with the columns `id`, `name`, `price`, `category`, `description`, `image_url` and `created_at`, plus a public `images` storage bucket.
