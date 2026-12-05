# Sirah – Installation

## Requirements

- PHP 8.3, 8.4, or 8.5. Enable the database driver for your chosen engine and the ZIP extension required by OpenSpout. On Windows, enable `extension=zip` in the active `php.ini`. Check the loaded configuration with `php --ini` and package requirements with `composer check-platform-reqs` after installing dependencies.
- Composer 2.x
- Node.js `^20.19.0 || >=22.12.0`, as required by Vite 8
- SQLite with `pdo_sqlite` (default), or MySQL with `pdo_mysql`

## Quick Start

```bash
# 1. Clone / copy project
git clone https://github.com/mulihani/sirah.git
cd sirah

# 2. Create the environment file
cp .env.example .env

# 3. Install PHP dependencies and generate the application key
composer install
php artisan key:generate

# 4. Install Node dependencies & build assets
npm install
npm run build
```

On Windows PowerShell, use `Copy-Item .env.example .env` in place of `cp`.
Set `APP_URL` in `.env` and follow the instructions below for your chosen database.

### SQLite

Keep `DB_CONNECTION=sqlite` in `.env` and run `php artisan sirah:install`. With the default SQLite configuration, the installer creates `database/database.sqlite` if needed, runs migrations, creates the storage link, and seeds the administrator and settings. It also offers to seed sample content.

### MySQL

Create a MySQL database and set its connection details in `.env`:

```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=sirah
DB_USERNAME=root
DB_PASSWORD=your_password
```

To initialize the selected MySQL database, run:

```bash
php artisan migrate:fresh --seed
php artisan storage:link
```

`migrate:fresh --seed` drops any existing tables in the selected database, recreates the schema, and seeds the administrator, settings, and sample content. Use a database dedicated to this installation. The command initializes MySQL independently of the SQLite file.

### Start the application

Run `php artisan serve` for local development.

## Admin Access

Both setup paths seed a default administrator account:

| Field    | Value             |
|----------|-------------------|
| URL      | /admin            |
| Email    | admin@sirah.test  |
| Password | password          |

After signing in, open **My profile** from the account menu and change the default email and password.

Use `sirah:install` for initial setup. Rerunning it resets the password for the default email or recreates that account if its email has changed. It also reapplies the default site settings and can overwrite sample records if you opt into sample data again.

## Add a New Language

1. `mkdir lang/fr`
2. Copy files from `lang/en/` into `lang/fr/`
3. Translate the strings
4. The language appears in the public switcher and in language-aware content forms. See [localization](localization.md#adding-a-new-language) for the lists that require a code change.

## Mail Configuration

Set `MAIL_MAILER`, `MAIL_HOST`, `MAIL_PORT`, etc. in `.env`.
Update `contact_email` in Admin → Settings.
The example environment uses the `log` mailer. Select and configure a delivery transport to receive contact messages by email.
