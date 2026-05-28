# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository overview

Single-file static landing page for "増田 翼 - AI Solutions" (Tsubasa Masuda, an AI solutions consultant). The entire site lives in `index.html` — there is no build system, package manager, test suite, or linter. Content is in Japanese.

## Running / previewing

There is no build step. To preview locally, open `index.html` directly in a browser, or serve the directory with any static server (e.g. `python3 -m http.server`). Changes to `index.html` are reflected on reload.

## Architecture

Everything is inlined into one HTML document. Three concerns share the file:

1. **Styling** — Tailwind CSS is loaded from the CDN (`cdn.tailwindcss.com`) with a small inline `tailwind.config` extending `fontFamily` (Inter + Noto Sans JP via Google Fonts). A `<style>` block at the top defines the dark background (`#0a0510`), text selection color, and the `.fade-up` / `.fade-left` / `.fade-right` scroll-animation classes plus `.is-visible` / `.delay-100` / `.delay-200` modifiers.

2. **Structure** — Page sections in order: fixed `<nav>`, Hero, `#services` (3-card grid), `#profile`, `#contact` (mailto link), footer. Anchor links in the navbar jump to the section IDs. Icons are inline SVGs (Lucide-style); there is no icon library dependency.

3. **Behavior** — A single `<script>` at the bottom sets up an `IntersectionObserver` that adds `is-visible` to any `.fade-up` / `.fade-left` / `.fade-right` element when it enters the viewport, then unobserves it. A `setTimeout` fallback reveals already-on-screen elements 100ms after `DOMContentLoaded` so the hero is visible without scrolling.

## Conventions

- Keep visible copy in Japanese; the brand/section headers (`Services`, `Profile`, `Contact`) are intentionally English.
- The purple accent (`purple-400` → `purple-600`, with `purple-500/10`–`/30` for surfaces and borders) is the only brand color — don't introduce additional palettes.
- To make a new element animate in on scroll, add one of `fade-up` / `fade-left` / `fade-right` (optionally with `delay-100` / `delay-200`); the existing observer will pick it up — no JS changes needed.
- New Tailwind utilities work out of the box because of the CDN; if you need a new font family or theme token, extend the inline `tailwind.config` rather than adding a build pipeline.
