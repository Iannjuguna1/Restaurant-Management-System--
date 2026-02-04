# Restaurant Management System

Restaurant Management System is a plain PHP + MySQL web app for browsing a menu, placing orders, managing carts, and making reservations. It includes a customer-facing site and an admin dashboard for managing products, orders, users, and reservations.

## Features

Customer
- Browse menu, categories, and product quick views
- Search items and add to cart
- Checkout with payment method selection
- View order history
- Manage profile, password, and address
- Create and manage reservations
- Contact form with rating

Admin
- Secure admin login
- Dashboard stats (users, orders, products)
- Manage products (create/update with image upload)
- View orders by status (pending/placed/completed)
- Manage reservations
- View user accounts and messages
- Create admin accounts

## Tech stack

- PHP (PDO for database access)
- MySQL/MariaDB
- HTML/CSS/JavaScript
- Swiper slider and Font Awesome via CDN

## Project structure

- `admin/` - Admin dashboard pages
- `admin copy/` - Duplicate/alternate admin pages
- `components/` - Shared headers/footers, DB connection, cart helpers
- `css/` and `js/` - Styles and scripts
- `images/` - Static site images
- `uploaded_img/` - Product image uploads
- `project images/` - Project screenshots/assets
- `food_db.sql` - Database schema and seed data

## Key pages

Customer
- `home.php`, `home1.php` - Landing pages (two variants)
- `menu.php`, `category.php`, `quick_view.php` - Menu browsing
- `search.php` - Search
- `cart.php` - Cart management
- `checkout.php` - Checkout and order creation
- `orders.php`, `orders1.php` - Order history (two variants)
- `reservation.php`, `reservation_change.php`, `reservation_update.php`, `reservation_summary.php` - Reservation flow
- `contact.php` - Contact form with rating
- `login.php`, `register.php` (and `login1.php`, `register1.php`) - Auth and registration
- `profile.php`, `update_profile.php`, `update_password.php`, `update_address.php` - Account management

Admin
- `admin/admin_login.php` - Admin login
- `admin/dashboard.php` - Admin dashboard
- `admin/products.php`, `admin/update_product.php` - Product management
- `admin/placed_orders.php`, `admin/pending_orders.php`, `admin/completed_orders.php` - Orders by status
- `admin/manage_reservations.php` - Reservation management
- `admin/messages.php` - Contact messages
- `admin/users_accounts.php` - User management
- `admin/register_admin.php`, `admin/admin_accounts.php` - Admin accounts

## Local setup

1. Install a local PHP stack (XAMPP/WAMP/MAMP) with MySQL/MariaDB.
2. Create a database named `food_db` and import `food_db.sql`.
3. Update `components/connect.php` if your DB credentials differ.
4. Ensure `uploaded_img/` is writable by the web server.
5. Place the project in your web root and open:
   - Customer site: `http://localhost/Restaurant-Management-System--/home1.php`
   - Admin site: `http://localhost/Restaurant-Management-System--/admin/admin_login.php`

## Default admin credentials

The seed data in `food_db.sql` creates a default admin:
- Username: `admin`
- Password: `111` (stored as SHA1)

## Database schema

Included tables in `food_db.sql`:
- `admin`, `users`, `products`, `cart`, `orders`, `messages`

Code references additional fields/tables you may need to add:
- `reservation` table (used by reservation pages)
- `messages.rating` column (used by `contact.php`)

## Notes and gaps

- `Mpesa_transaction.php` posts to `process_payment.php`, which is not present.
- `admin copy/` mirrors `admin/` and appears to be an alternate version.
- `.github/workflows/laravel.yml` is a Laravel CI template and is not used by this app.

## License

Add a license file if you intend to distribute this project.
