# ProxyCart

A web app that connects travellers and shoppers. Shoppers post what they want bought, travellers post the routes they're taking, and a traveller can pick up an order along the way and earn a little on the trip.

I built it in the foundations phase of the ALX Software Engineering programme.

![ProxyCart home page](https://github.com/Issmuth/ProxyCart/assets/130219401/a1f503da-bb25-4026-b0d0-eb85e3615e59)

## Stack

PHP with the Slim framework for the API, MySQL, and HTML, CSS, JavaScript and jQuery on the front end.

## Run it locally

You need PHP, Composer and MySQL.

```bash
git clone https://github.com/Issmuth/ProxyCart.git
cd ProxyCart
composer install

# set up the database
sudo mysql < setup_db.sql
php setup_db.php
php database_dumps/city_dump/city_dump.php

# start the API and the app in two terminals
php -S localhost:5000 -t api/public
php -S localhost -t app/public
```

## How it works

1. **Sign in**

   ![Sign in page](https://github.com/Issmuth/ProxyCart/assets/130219401/f330f877-5b3d-4c48-a60e-73013334469a)

2. **Post an order** if you're a shopper

   ![Order form](https://github.com/Issmuth/ProxyCart/assets/130219401/ca7b0fb6-f943-4c82-a0d0-c7ad928424ab)

3. **Post a route** if you're travelling

   ![Route form](https://github.com/Issmuth/ProxyCart/assets/130219401/b9651b0b-b93a-4bba-a71e-cb5bd779cbb5)

The idea grew into [CartWings](https://github.com/Issmuth/CartWings).

## Author

Ismael Muzemil ([LinkedIn](https://www.linkedin.com/in/issmuth/))
