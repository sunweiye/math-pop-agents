---
name: math-pop-i18n
description: Implement and verify language tags, available translations, locale-aware numbers and offline copy for the app, worker and recovery entry.
---

# Localization

Keep the language tag, selected catalog and number locale separate. Use the coding skill for implementation and the handoff skill for evidence.

## Separate language tags, translations and number formats

- Let `AppLocale` describe a standard language tag independently of available catalogs. Share one parser and canonicalization path with maintained offline registry data. Validate syntax and registered core subtags. Document extension limitations. A hand-written list, split, regular expression or Intl alone cannot cover all valid HTML language tags.
- Use the saved language choice when supported. In automatic mode, handle browser `languages` in preference order, with `language` or `userLanguage` as fallback. Reject malformed, null, empty and non-string values safely. Default to English if needed. Derive available translations from bundled resources.
- Select copy from available catalogs and preserve the full valid number locale separately. For browser preferences `fr-CA` then `de` with the default catalogs, use German copy and Canadian French number formatting. Use Vue I18n and Intl dynamically, retaining region and numbering-system extensions. If Intl cannot use the tag, fall back to English numbers independently. Never maintain a separator table.
- Provide an English static default and update the document title and `lang` to match the actual copy. Use `zh-Hans` for Simplified Chinese. Agree on script or regional variants before adding them.

## Assign each message to its consumer

Use UTF-8 JSON files named by base language (`en.json`, `de.json`, `zh.json`). Keep all visible text, accessible names, titles and status announcements there.

| Owner | Files and content |
| --- | --- |
| App | `src/i18n/locales/` with `lang` and `messages`. Include branding, orientation, PWA, recovery, shared actions, difficulty, language names, sound, unavailable audio and storage feedback. |
| Each game | `src/games/<game>/i18n/locales/` with message groups directly at the root. Number Queue owns setup, pieces, progress, results, theme goals and penalties. A game owns any extra settings it contributes. |

Load game catalogs through relative imports. Keep keys local even when different games use identical names. Do not merge game messages into the global instance. Shared runtime code cannot import, scan, re-export or take types from game catalogs. Adding or removing one game must leave other catalogs intact.

Reuse the app's selected catalog ID and Vue I18n instance. Use `t()` for shared copy and a game-local `gameT()` helper for game copy, falling back to that game's English. Reuse interpolation support. Avoid per-piece translation tables and independent game language selectors.

## Store keys and translate on demand

- Put fixed menu, panel or state data in module-level `UPPER_SNAKE_CASE` constants. Store commands, icons and keys such as `titleKey` and `primaryKey`. Derive shared key types from the relevant `Catalog['messages']` group and game keys from that game's English JSON. Use `as const satisfies Record<…>` for exhaustive mappings.
- Select the active branch first. Translate in the template or a reactive `computed`. Do not freeze translations during module load or setup, rebuild static tables on changes, or translate hidden branches. Use computed text for live conditions such as cache status. A single conditional label needs no table.
- Pass named parameters, formatted numbers and plural counts at the point of use. For example, `t('pwa.statusLabel', { status: t(statusKey) })`. Avoid concatenating translated fragments. Translate rendered options and assistive content, preserving each language's self-name.

## Offline recovery and verification

Share pure selection logic and public resources across the app, worker HTML renderer and separately built Vue recovery entry. Derive recovery copy from those resources. Keep the worker free of DOM, Vue I18n and app imports. Precache the independent recovery assets. Return escaped static text and a native GET retry action in the fallback HTML even if the Vue entry cannot load. No startup, switch or recovery may need a translation download.

- Compare each scope with its English key paths, string types and named placeholders. Check approved copy independently, including punctuation, whitespace and accessible text. Do not generate expectations from the implementation.
- Exercise bare languages, `zh-DE`, `de-CN`, scripts, extensions, malformed inputs, unsupported catalogs, preference order, English fallback and number output against the selected Intl formatter.
- Change language and state on the same mounted instance, then restore automatic selection. Check title, language, copy, interpolation, accessible names, live feedback and actions. Verify the actual requested keys, including absence of hidden branches' exclusive keys, independently of render counts.
- Inspect dependency graphs and built worker and recovery scripts for game copy. Test the production build with the origin unavailable, including offline reopen and recovery without the game bundle. Check for raw keys and unwanted network requests.

## First registry build

The technical lead obtains the [IANA Language Subtag Registry](https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry) from the [official registry index](https://www.iana.org/assignments/language-subtags-tags-extensions/). Use a bounded download or a trusted local copy of the same plain-text data. Record the source URL, retrieval date when known, the header's `File-Date` and the SHA-256 digest of the original bytes. Verify any supplied digest before parsing. Check the header, `%%` record separators and required fields. Generate local validation data with the selected parser, include the required data in the game project, document the command and test valid and invalid tags offline. A clean install, build and test run must not require a separate registry download.

If the network is unavailable, use a verified local snapshot with recorded provenance. If none exists, report the missing input and leave registry verification open. Continue independent work. Never substitute a hand-written list, invent dates or fetch registry data during gameplay.
