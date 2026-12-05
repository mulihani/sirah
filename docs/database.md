# Sirah – Database Schema

This document covers the eight Sirah application tables. Types follow the Laravel migrations. SQLite represents JSON columns as text.

## Core Tables

### `settings`
The settings table stores global site configuration. The seeder creates or updates record `1`, and the admin navigation targets that record. The model reads the first row. The schema permits multiple rows, so the single-record behavior is an application convention.

| Column | Type | Description |
|--------|------|-------------|
| id | bigint PK | Seeded record uses ID 1 |
| owner_name | string | Name of the site owner |
| contact_email | string | Target email for contact form |
| default_language | string | Fallback locale (e.g. `en`) |
| site_active | boolean | Maintenance mode toggle |
| maintenance_message | text | Message shown when site is inactive |
| site_logo | string | Path to custom logo |
| site_favicon | string | Path to custom favicon |
| show_site_name | boolean | Toggle Visibility of site name next to logo |

---

### `profiles`
Stores biographical information for each language.

| Column | Type | Description |
|--------|------|-------------|
| id | bigint PK | |
| language | string(10) | **UNIQUE** (ar, en, etc.) |
| title | string | Name/Identity shown in hero |
| hero_title | string | Main heading (e.g. Developer) |
| hero_subtitle | string | Tagline |
| about_title | string | Title for About Section |
| about_me | text | Biographical content |
| profile_photo | string | Path to hero image |
| about_photo | string | Path to secondary profile image |
| stats | json | `[{"label": "Title", "value": "20+"}]` |
| created_at, updated_at | timestamps | Record timestamps |

---

### `categories`
Categorization system for various modules.

| Column | Type | Description |
|--------|------|-------------|
| id | bigint PK | |
| type | string | Indexed. The admin form offers `work`, `page`, `skill`, and `certification`. Defaults to `work`. |
| name | string | Display name |
| slug | string | URL identifier |
| language | string(10) | Indexed |
| options | json | Optional metadata |
| created_at, updated_at | timestamps | Record timestamps |

**Unique Key:** `(slug, language)`

---

## Content Tables

### `works`
Portfolio projects.

| Column | Type | Description |
|--------|------|-------------|
| id | bigint PK | |
| title | string | |
| slug | string | |
| description | longtext | Nullable. Stores content builder blocks as JSON. Eloquent casts it to an array. |
| cover_image | string | Primary card image |
| video_url | string | Embeddable video link |
| links | json | `[{"label": "Source", "url": "..."}]` |
| language | string(10) | Indexed |
| category_id | nullable FK | References `categories.id`. Set to null when that category is deleted. |
| sort_order | unsigned integer | Defaults to 0 |
| published_at | timestamp | Nullable |
| created_at, updated_at | timestamps | Record timestamps |

**Unique Key:** `(slug, language)`

### `work_images`
Gallery for works.

| Column | Type | Description |
|--------|------|-------------|
| id | bigint PK | |
| work_id | FK | → `works.id` (cascade) |
| path | string | |
| caption | string | Optional text |
| sort_order | unsigned integer | Defaults to 0 |
| created_at, updated_at | timestamps | Record timestamps |

---

### `resumes`
Professional experience and education.

| Column | Type | Description |
|--------|------|-------------|
| id | bigint PK | |
| language | string(10) | **UNIQUE** |
| is_active | boolean | Defaults to true |
| summary | text | Professional summary |
| experience | json | `[{title, company, period, description}]` |
| education | json | `[{degree, institution, period}]` |
| skills | json | Entries contain `name` and can include `level`, `category`, `icon`, and `show_on_homepage`. |
| certifications | json | Entries contain `name` and can include `issuer`, `year`, and `category`. |
| pdf_path | string | Downloadable CV |
| created_at, updated_at | timestamps | Record timestamps |

---

### `pages`
Static content pages.

| Column | Type | Description |
|--------|------|-------------|
| id | bigint PK | |
| title | string | |
| link_title | string | Text for navigation link |
| slug | string | |
| content | longtext | Rich text body |
| language | string(10) | Indexed |
| category_id | nullable FK | References `categories.id`. Set to null when that category is deleted. |
| is_published | boolean | Defaults to true |
| display_position | string | Admin options are `none`, `header`, `footer`, and `both`. Defaults to `none`. |
| created_at, updated_at | timestamps | Record timestamps |

**Unique Key:** `(slug, language)`

---

### `social_links`
External social media presence.

| Column | Type | Description |
|--------|------|-------------|
| id | bigint PK | |
| platform | string | e.g. `github`, `linkedin` |
| url | string | |
| icon | string | Icon class or name |
| sort_order | unsigned integer | Defaults to 0 |
| created_at, updated_at | timestamps | Record timestamps |
