# Orlando Briceño — portfolio

Astro 5 + Tailwind CSS v4, with React islands for the interactive parts. Bilingual: English at `/`, Spanish under `/es`.

```bash
pnpm install
pnpm dev          # http://localhost:4321
pnpm build        # static output in dist/
pnpm preview
pnpm check:i18n   # en/es keys match and every t('...') key exists
```

- Translations live in `src/i18n/locales/{en,es}.json`; use `useTranslations(lang)` from `src/i18n/utils.ts`.
- Pages in `src/pages` are thin wrappers around `src/views/*`, which take a `lang` prop.
- Interactive pieces are React islands in `src/components/islands`; scroll animations are in `src/scripts/site-motion.ts`.

## Icons and social cards

- Favicons in `public/` (`favicon.ico`, `favicon-*.png`, `apple-touch-icon.png`, `android-chrome-*.png`, plus `.webp` copies) come from the social profile photo, `../Orlando Briceño/brand/assets/foto-perfil.png`. The 16/32 px sizes and the `.ico` use a tighter crop on the face; regenerate all of them together if the photo changes.
- Default Open Graph card: `public/meta-og.jpg` (English) and `public/meta-og-es.jpg` (`/es` routes), chosen by `lang` in `src/layouts/BaseLayout.astro`. Each is a 1200×630 capture of the top of the home page in that language.
- Keep social cards as JPG and light (under ~300 KB). WhatsApp ignores WebP and heavy images and shows the favicon instead. Blog posts emit a JPG copy of their WebP cover in `src/views/BlogPostPage.astro`.
- The home title and description come from `home--meta-title` / `home--meta-description` in the locale files.
