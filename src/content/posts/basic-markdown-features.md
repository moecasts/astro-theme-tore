---
title: Basic Markdown Features Demo
slug: basic-markdown-features
description: Comprehensive demonstration of standard Markdown syntax including typography, lists, code blocks, tables, blockquotes, images, and footnotes
date: 2026-12-02
thumbnail: /images/placeholder.svg
categories:
  - Blog
  - Tutorial
tags:
  - Markdown
  - Tutorial
filters:
  - Develop
locale: en-US
---

## Introduction

This article demonstrates the basic Markdown features supported by this theme, covering headings, inline formatting, lists, blockquotes, code blocks, tables, images, horizontal rules, and footnotes. For diagrams, math equations, and embedded media, see the [Advanced Markdown Features Demo](/posts/advanced-markdown-features).

## ✍️ Headings & Typography

Markdown supports six levels of headings (`#` through `######`). Since the post title uses `H1`, article content typically starts from `H2`:

### Heading Level 3 (`###`)

#### Heading Level 4 (`####`)

##### Heading Level 5 (`#####`)

###### Heading Level 6 (`######`)

### Inline Text Formatting

You can combine standard inline styles within any paragraph:

- **Bold text** using `**bold**` or `__bold__`
- *Italic text* using `*italic*` or `_italic_`
- ***Bold and italic*** using `***bold and italic***`
- ~~Strikethrough~~ using `~~strikethrough~~`
- `Inline code` using `` `backticks` ``
- [External links](https://astro.build) and internal links like [About](/about)

## 📋 Lists

### Unordered List

- First item
- Second item with nested points:
  - Nested item A
  - Nested item B
    - Deeply nested item
- Third item

### Ordered List

1. Install dependencies with `pnpm install`
2. Start the development server with `pnpm dev`
3. Build the static site:
   1. Run type checking (`pnpm astro check`)
   2. Generate output (`pnpm build`)

### Task List

- [x] Headings and inline text formatting
- [x] Ordered, unordered, and nested lists
- [x] Syntax-highlighted code blocks and scrollable tables
- [ ] Write your own first blog post

## 💬 Blockquotes

> Simplicity is prerequisite for reliability.
>
> — Edsger W. Dijkstra

Multi-paragraph and nested blockquotes are also supported:

> First paragraph inside a blockquote with **bold** and `inline code`.
>
> > Nested blockquote for secondary commentary or replies.

## 💻 Code Blocks

Fenced code blocks use Shiki for syntax highlighting across multiple languages:

```typescript
interface PostMeta {
  title: string;
  slug: string;
  tags: string[];
}

export function formatPostTitle(post: PostMeta): string {
  return `${post.title} (${post.tags.join(', ')})`;
}
```

```bash
pnpm dev
pnpm astro check
pnpm build
```

## 📊 Tables

### Standard Table

| Feature | Markdown Syntax | Supported |
| :--- | :---: | ---: |
| Bold | `**text**` | Yes |
| Italic | `*text*` | Yes |
| Inline Code | `` `code` `` | Yes |
| Strikethrough | `~~text~~` | Yes |

### Wide Table (Horizontal Scroll)

When a table exceeds the article container width, it automatically renders inside a scrollable wrapper with rounded borders:

| Category | Recommended Practice | Anti-Pattern to Avoid | Notes & Verification |
| :--- | :--- | :--- | :--- |
| Typography | Start article sections with `##` (`H2`) and keep heading hierarchy consistent | Skipping heading levels or using multiple `H1` headings for styling | Improves accessibility and outline navigation |
| Code Blocks | Always specify the language identifier after opening triple backticks | Leaving code blocks untagged without highlighting | Enables accurate Shiki syntax highlighting |
| Wide Tables | Use concise column headers and keep cell values clear and scannable | Stuffing entire paragraphs into narrow multi-column table cells | Automatically scrolls horizontally when wider than the viewport |
| Media & Assets | Store static images under `public/images/` and provide meaningful alt text | Leaving `alt` attributes empty on informative figures | Supports optional captions via adjacent italic text |

## 🖼️ Images & Captions

An image followed directly by italic text is rendered with a centered caption:

![Placeholder preview image](/images/placeholder.svg)
*Example image with a centered caption underneath*

## ➖ Horizontal Rules & Footnotes

Use three hyphens (`---`) to separate major sections cleanly.

---

Markdown also supports reference-style footnotes[^1] for citations and side notes[^2].

## 📝 Summary

With standard Markdown and GitHub Flavored Markdown (GFM) support, you can write structured technical articles cleanly without leaving plain text.

Happy writing! ✨

[^1]: Footnotes automatically generate anchor links and jump-back icons at the bottom of the article.
[^2]: You can include inline formatting like **bold** or `code` inside footnote definitions.
