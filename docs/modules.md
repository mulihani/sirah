# Sirah – Modules

## Profile Module ✨

**Model:** `App\Models\Profile`  
**Resource:** `App\Filament\Resources\ProfileResource`  

The Profile module handles personal branding and hero section content. It is fully **multi-language**, allowing a unique profile per active language.

- **Hero Section**: `title`, `hero_title`, `hero_subtitle`, `profile_photo`.
- **About Section**: `about_title`, `about_me`, `about_photo`.
- **Stats**: A JSON repeater for key metrics (e.g. "Projects: 50+", "Experience: 10 yrs").

---

## Works Module

**Model:** `App\Models\Work`  
**Resource:** `App\Filament\Resources\WorkResource`  
**Routes:** `/{locale}/works`, `/{locale}/works/{slug}`

The Works module stores case-study content as JSON blocks from the content builder.

The homepage and works list show records for the requested language with a non-null `published_at` at or before the current time. The detail route resolves a work by slug with language fallback. It currently applies no publication-date filter. The sitemap includes works with any non-null publication date, including future dates.

### Dynamic Blocks:
1. **Rich Text**: Standard HTML content for narrative.
2. **Feature Grid**: A grid of icons, titles, and descriptions for key project highlights.
3. **Challenge & Solution**: Specific layout for presenting problem-solving facets of a project.

**Media & Links:**
- Supports a single **Cover Image**.
- **Gallery**: Multiple images with captions and ordering.
- **Video**: URL for embeddable project videos (YouTube/Vimeo).
- **External Links**: Dynamic list of project-related URLs (GitHub, Live Demo, etc.).

---

## Resume Module

**Model:** `App\Models\Resume`  
**Resource:** `App\Filament\Resources\ResumeResource`  
**Route:** `/{locale}/resume`

- **One resume per language** (UNIQUE constraint).
- **Structured Data (JSON)**:
  - **Experience**: Title, Company, Period, Description.
  - **Education**: Degree, Institution, Period.
  - **Skills**: Name, category, icon, and a homepage visibility toggle. Levels are `beginner`, `intermediate`, `advanced`, and `expert`.
  - **Certifications**: Name, issuer, year, and category.
- **PDF**: Optional downloadable résumé.
- **Visibility**: The résumé page and header link use the resolved record after language fallback. The page returns HTTP 404 and the header omits the link if the record is missing or inactive. Homepage skills use the requested language's record and the individual skill's `show_on_homepage` flag. The sitemap currently lists the résumé route regardless of activation.

---

## Pages Module

**Model:** `App\Models\Page`  
**Resource:** `App\Filament\Resources\PageResource`  
**Route:** `/{locale}/{slug}`

- **Publication**: The detail route resolves published pages only and uses language fallback.
- **Navigation Support**: `display_position` accepts `none`, `header`, `footer`, or `both` in the admin form. Public navigation includes only published pages in the application locale.
- **Link Customization**: `link_title` allows a different name in the menu than the page title.

---

## Categories Module

**Model:** `App\Models\Category`  
**Resource:** `App\Filament\Resources\CategoryResource`

Categories are language-specific and grouped by the `type` column. The admin form supports `work`, `page`, `skill`, and `certification`.

Works and pages use the nullable foreign key `category_id`. Skills and certifications store the selected category slug inside the résumé's JSON fields.

---

## Settings Module

**Resource:** `App\Filament\Resources\Settings\SettingResource` (list and edit routes)
**Model:** `App\Models\Setting`

The settings menu opens the seeded record with ID `1`.

- **Identity**: Owner name, site logo, favicon, and a toggle for showing the site name beside the logo.
- **Maintenance**: `site_active` toggle and `maintenance_message`.
- **Global**: `contact_email`, `default_language`.

---

## Social Links

**Model:** `App\Models\SocialLink`  
**Resource:** `App\Filament\Resources\SocialLinkResource`

Links are ordered by `sort_order` in the public footer. Icons are stored as CSS class names, and the public layout loads Font Awesome and Devicon.

---

## Contact System

**Controller:** `App\Http\Controllers\ContactController`  
**Service:** `App\Services\ContactMailService`  
**Mail:** `App\Mail\ContactMail`

- The form validates inputs and allows up to six submissions per minute. The mail service sends to the configured `contact_email` and falls back to `mail.from.address`.
- Uses `ContactMail` for clean, responsive email templates.
