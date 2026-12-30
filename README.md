# PHP Calculator

Simple PHP calculator that adds, subtracts, multiplies and divides two numbers.

## Features

- Add, subtract, multiply and divide two numbers
- Calculations are handled by a small PHP class

## Tech stack

PHP and HTML

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP server.
2. Copy this folder into the web root as `php-calculator` (for XAMPP, `htdocs/php-calculator`).
3. Start Apache and open `http://localhost/php-calculator/calculator.php`.

Or use PHP's built-in server:

```bash
php -S localhost:8000
```

Then open http://localhost:8000/calculator.php.

## Known issues

- Dividing by zero is not handled.
- Input is not checked, so text values can cause errors.
- `cal.css` is linked but is not in the repository, so the page is unstyled.
