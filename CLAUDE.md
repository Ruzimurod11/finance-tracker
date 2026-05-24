# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Expense/finance tracker built with React 19 + Vite. This is a teaching starter project that **intentionally ships with a bug, rough UI, and messy code** (per README) — these are fixed incrementally as part of a course, so don't assume existing code reflects a desired final state.

## Commands

```bash
npm install      # install dependencies
npm run dev      # start Vite dev server at http://localhost:5173
npm run build    # production build to dist/
npm run preview  # serve the production build locally
npm run lint     # run ESLint over all .js/.jsx files
```

There is no test setup in this project.

## Architecture

The entire app is a single component: `src/App.jsx`. `src/main.jsx` mounts it under `<StrictMode>`. State (transactions, the add-transaction form fields, and the two filters) lives in `useState` hooks within `App`; there is no router, store, or backend — transactions are seed data held in memory and reset on reload.

## Known issue to be aware of

Transaction `amount` values are stored as **strings** (both in the seed data and from the number `<input>`). The income/expense/balance totals use `reduce((sum, t) => sum + t.amount, 0)`, which performs string concatenation rather than numeric addition. Coerce amounts to numbers (e.g. `Number(t.amount)`) when fixing or adding math over amounts.

## Conventions

- ESLint flat config (`eslint.config.js`); `no-unused-vars` ignores names matching `^[A-Z_]` (constants/components).
- Component-scoped styles in `src/App.css`; global styles in `src/index.css`.
