# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.0.1] - 2026-12-02

### Added

- Basic Markdown features demo post (`src/content/posts/basic-markdown-features.md`)

### Fixed

- Wrap Markdown tables in a horizontally scrollable container (`.table-wrapper` via `src/lib/rehype-table-wrapper.ts`) and add CSS fallback in `src/styles/prose.css` so wide tables display scrollbars instead of being clipped

## [2.0.0] - 2026-12-02

### Added

- About page with configurable sections (`src/components/pages/about-page.tsx`, `src/pages/[...locale]/about.astro`) and documentation
- Category filter support for blog index and category pages
- Theme update script (`scripts/update-theme.js`)
- Custom GritQL syntax highlighting grammar for Shiki (`src/config/shiki/gritql.tmLanguage.json`)

### Changed

- **Breaking**: Upgrade Astro to v7 (`7.4.13`) and core integrations (`@astrojs/mdx` v8, `@astrojs/react` v7, `@vite-pwa/astro` v2, `astro-pagefind` v2, `typescript` v6)
- **Breaking**: Migrate Content Collections from legacy `src/content/config.ts` to Astro Content Layer API (`src/content.config.ts` with `glob` loader, `.id`, and `render(entry)`)
- **Breaking**: Require Node.js `>=22.23.4` (CI updated to Node.js 24 and `ubuntu-24.04`)
- Update `astro.config.ts` to configure remark/rehype plugins via `unified` markdown processor
- Upgrade Biome to v2.6 (`biome.json`) and optimize index/pagination components

## [1.0.0] - 2025-01-20

### Added

- Initial release of Astro Theme Tore
- Blog functionality with MDX support
- Portfolio section for showcasing projects
- Multi-language support (i18n) with English and Chinese
- Dark mode with system preference detection
- Full-text search powered by Pagefind
- RSS feed generation
- Sitemap generation
- SEO optimization with meta tags
- Responsive design for all devices
- shadcn/ui components integration
- Math rendering with MathJax
- Mermaid diagram support
- Reading time calculation
- Categories and tags system
- Pagination for blog posts and portfolios
- PWA support
- Image optimization
- TypeScript support
- Tailwind CSS 4 integration
- GitHub Actions workflow for deployment

### Features

- **Performance**: Lightning-fast static site generation
- **Accessibility**: WCAG 2.1 AA compliant
- **Developer Experience**: Hot reload, TypeScript, ESLint, Prettier
- **Customization**: Easy to customize colors, fonts, and layouts
- **Content Management**: Type-safe content collections with Zod

### Components

- Header with navigation and language switcher
- Sidebar with categories and tags
- Blog post cards with thumbnails
- Portfolio cards with project details
- Search dialog with keyboard shortcuts
- Theme toggle button
- Floating action button (FAB)
- Pagination component
- Empty state component
- Various UI components from shadcn/ui

### Documentation

- Comprehensive README with setup instructions
- Contributing guidelines
- License file
- Environment variables example
- Code of conduct

[2.0.1]: https://github.com/moecasts/astro-theme-tore/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/moecasts/astro-theme-tore/compare/v1.0.0...v2.0.0
[1.0.0]: https://github.com/moecasts/astro-theme-tore/releases/tag/v1.0.0
