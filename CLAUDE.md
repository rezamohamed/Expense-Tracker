# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A React-based expense tracker with Vite. The codebase is intentionally buggy and poorly structured as a learning project for a course.

## Commands

```bash
npm install      # Install dependencies
npm run dev      # Start dev server at http://localhost:5173
npm run build    # Build for production
npm run lint     # Run ESLint
npm run preview  # Preview production build
```

## Architecture

Single-page React app with all logic in `src/App.jsx`. State management via React hooks (`useState`). Styling via CSS modules imported directly.

### State Shape
- `transactions`: Array of `{ id, description, amount, type, category, date }`
- `description`, `amount`, `type`, `category`: Form input state
- `filterType`, `filterCategory`: Filter dropdown state

### Categories
`["food", "housing", "utilities", "transport", "entertainment", "salary", "other"]`
