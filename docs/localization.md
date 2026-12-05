# Sirah – Localization System

## How It Works

Languages are defined by **folder existence** in `/lang`:

```
lang/
  ar/       ← Arabic
  en/       ← English
  fr/       ← French (add to enable)
```

`LanguageService::getAvailableLanguages()` scans the `/lang` directory at runtime.

## Routes

Public content routes use the `/{locale}` prefix:

```
/en/works
/ar/resume
/en/contact
```

The root `/` redirects to the default language set in Settings while the public site is active. The health endpoint `/up`, `/sitemap.xml`, `/robots.txt`, and the admin panel have their own routes outside the language prefix.

## Middleware & Detection

- **SetLocale Middleware**: Reads `{locale}` from the route. For an available language, it sets the application locale to that language. For an unavailable language, it sets the application locale to the configured default while the original route parameter is still passed to the controller.
- **LanguageService**: Provides available languages and system-wide locale logic.

## Translation Files

Use `__('file.key')` in Blade views for static strings:

```php
__('navigation.home', [], 'en')  // Home
__('app.site_name', [], 'ar')    // سيرة
```

## Content Translation

Most content modules in Sirah are language-specific:

- **Works, Pages, Categories**: Have a `language` column and a unique slug per language.
- **Resumes & Profiles**: Have a **UNIQUE** language column (only one record per language).
- **Content details**: `FallbackService::getContent()` checks the requested language and then the configured default for work details, published page details, and the résumé. The résumé route returns HTTP 404 if the resolved record is missing or inactive. An inactive record in the requested language takes precedence over a record in the default language.
- **Lists and home**: The works list, homepage works, homepage profile, and homepage résumé are queried for the requested language only. Navigation pages are queried for the application locale and must be published.

## Adding a New Language

```bash
cp -r lang/en lang/fr
# Translate the strings in lang/fr/*.php
```

The new language `fr` appears in the public language switcher and in content forms that use `LanguageService`, such as Works and Profiles. Add content records in that language as needed.

The default-language dropdown in Settings, the admin interface language switcher, and the sitemap's static URLs currently list only Arabic and English. Including the new language in those lists requires updating their respective code.
