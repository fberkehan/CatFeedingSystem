# Cat Feeding System (Mama Destek Sistemi)

A small PHP + MySQL web app that connects people who need food for stray or pet cats with people who want to donate.

## Overview
Cats are listed on a carousel on the home page, each with a name, description, photo and a running donation total. Visitors can add a new cat (with an uploaded photo) or record a donation for an existing one. The original project description (Turkish) states the goal as bringing pet owners who need food and potential donors together in one place.

![Cat Support System](https://i.hizliresim.com/3gy0aiz.jpg)

## Features
- Home page that loads all cats from the `kedi` MySQL table and shows them in a Bootstrap carousel
- Form to add a cat (name, description, optional photo upload; a default image is used when none is given)
- Donation form that adds the entered amount to a cat's stored donation total
- Animated side panel and custom styling (`main.css`, `main.js`)

## Tech stack
PHP (mysqli), MySQL, HTML/CSS, JavaScript, Bootstrap 4, jQuery, animate.css (all loaded from CDNs).

## Getting started
1. Install a local PHP + MySQL stack (for example XAMPP or MAMP) and place the project in the web root.
2. Create a database with a `kedi` table with the columns `id`, `kediName`, `kediDesc`, `kediResim`, `kediDonate`. No SQL dump is included, so derive the schema from the queries in `process.php`.
3. Edit the hard-coded MySQL connection settings in `index.php`, `process.php` and `mamagonderprocess.php` to match your local setup.
4. Open the site from your local web server (the redirects after saving point to `localhost`).

## Project structure
- `index.php` - cat carousel
- `yukle.php` / `process.php` - add a cat
- `mamagonder.php` / `mamagonderprocess.php` - donate to a cat
- `main.css`, `main.js` - styling and UI behavior

## Notes
This is an early project from 2022 kept for reference. It is not hardened for production use: queries are built by string concatenation and uploads are not validated.
