# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Layout

The git root contains a single app, `stockyapp/`. All npm commands must be run from inside `stockyapp/`. It is currently the unmodified Vue 3 + Vite starter template (`HelloWorld`, `TheWelcome`, and icon components are placeholder scaffolding).

## Commands

Run from `stockyapp/`:

- `npm install` — install dependencies
- `npm run dev` — Vite dev server with hot reload
- `npm run build` — production build
- `npm run preview` — preview the production build

There is no test runner or linter configured. Requires Node `^22.18.0 || >=24.12.0`.

## Architecture

- Vue 3 with `<script setup>` single-file components, plain JavaScript (no TypeScript), no router or state store.
- Entry: `src/main.js` imports `assets/main.css` and mounts `src/App.vue` onto `#app` in `index.html`.
- `vite.config.js` uses `@vitejs/plugin-vue` and `vite-plugin-vue-devtools`; the `@` alias resolves to `src/` (mirrored in `jsconfig.json`).
