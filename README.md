# Bill Generation (PHP + MySQL)

A small three-tier web app that generates a customer bill from database records. An HTML page takes the input, a PHP script queries MySQL, and the result is filled into a printable bill template.

Built as a college assignment to show how a page, a PHP backend and a database fit together.

## How it works

1. `index.html` asks for the customer.
2. `php/connect.php` opens the MySQL connection.
3. `php/bill.php` reads from the `Customer_details` and `Bill` tables and renders the bill.

The sample schema and data are described in `homeassignment.json`.

## Run it

1. Copy the `HA` folder into your web server's root (for example `htdocs` in XAMPP).
2. Create the database and the two tables from `homeassignment.json` and the files in `data/`.
3. Update the credentials in `php/connect.php`.
4. Open `http://localhost/HA/index.html`.

## Stack

HTML · CSS · PHP · MySQL
