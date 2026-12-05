# Sirah – Architecture

## Overview

Sirah is a single-owner personal portfolio platform built with:

- **Laravel 13** – Backend framework
- **Filament v5** – Admin panel (TALL Stack)
- **Blade, Alpine.js, and Tailwind CSS v4** – Frontend
- **SQLite** (default) or **MySQL** – Database

## Directory Structure

```
app/
  Console/Commands/SirahInstall.php   ← php artisan sirah:install
  Filament/
    Resources/
      CategoryResource.php
      PageResource.php
      ProfileResource.php             ← Profile & Hero branding
      ResumeResource.php
      SocialLinkResource.php
      WorkResource.php
      Settings/                       ← Record-based settings system
        SettingResource.php           ← Single-record management
  Http/
    Controllers/                      ← Thin controllers
    Middleware/CheckMaintenanceMode.php ← Returns HTTP 503 when the public site is inactive
    Middleware/SetLocale.php          ← Sets app locale from {locale} param
    Requests/StoreContactRequest.php  ← Form validation
  Mail/ContactMail.php                ← Contact form mailable
  Models/                             ← Profile, Work, Resume, Page, Category...
  Providers/Filament/AdminPanelProvider.php
  Providers/ViewServiceProvider.php   ← Supplies navigation and settings to public layouts
  Observers/                          ← Respond to model changes and manage files and cache
  Services/
    LanguageService.php               ← Scans /lang folders
    FallbackService.php               ← Content fallback logic
    ContactMailService.php            ← Messaging logic
database/
  migrations/                         ← Schema versioning
  seeders/                            ← Default & Sample data
lang/
  ar/ en/                             ← Translation dictionaries
resources/views/
  layouts/                            ← Core layouts & components
  pages/                              ← Blade templates for views
  emails/                             ← Mailable views
routes/web.php                        ← {locale} prefixed routes
docs/                                 ← System documentation
```

## Request Lifecycle

```
Browser → /{locale}/... → CheckMaintenanceMode → SetLocale → Controller → Blade response
```

Controllers query Eloquent directly for straightforward reads and use services for tasks such as localized content fallback and contact mail. The root route also checks maintenance mode and redirects to the configured default language. The sitemap, robots file, and admin panel have separate routes outside this public middleware group.

## Admin Panel

URL: `/admin`
Filament discovers resources under `app/Filament/Resources/` through `AdminPanelProvider`. The settings navigation opens record `1` for editing. See [the settings schema](database.md#settings) for how that convention is implemented.
