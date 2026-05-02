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

React app with component-per-file structure. State lives in `App.jsx` and is passed down via props.

### Components
- `App.jsx` - owns `transactions` state, renders child components
- `Summary.jsx` - calculates and displays income, expenses, balance (receives `transactions` prop)
- `TransactionForm.jsx` - local form state, calls `onAddTransaction` callback with new transaction
- `TransactionList.jsx` - local filter state, renders filtered transaction table (receives `transactions` prop)

### State Shape
- `transactions`: Array of `{ id, description, amount, type, category, date }`
- `amount` is a number (not string)

### Categories
`["food", "housing", "utilities", "transport", "entertainment", "salary", "other"]`
