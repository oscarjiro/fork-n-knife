# Fork & Knife

A PHP and MySQL restaurant-menu and ordering application, preserved as an early web-development project.

## Features

- Account registration, login, and password reset.
- Menu browsing, creation, editing, and categorization.
- Ordering, checkout, order modification, and order history.
- Tailwind CSS interface with JavaScript-driven interactions.

## Technology

PHP, MySQL via PDO, JavaScript, Tailwind CSS, and PHPMailer. Composer and npm dependency manifests are included.

## Local development

Use a local PHP environment with PDO MySQL support and a compatible MySQL database. Install dependencies with Composer and npm. Database configuration is in `config.php`; supply your own local settings. The original database schema is not included, so a fresh installation requires reconstructing it from the application queries. Supply SMTP_USER, SMTP_PASSWORD, and RECAPTCHA_SECRET_KEY through environment variables for the relevant integrations. Do not commit real credentials.

## Project status

This repository is retained for historical reference. It is not actively maintained or intended for production deployment. The original dependencies and implementation have not been validated against current runtimes.
