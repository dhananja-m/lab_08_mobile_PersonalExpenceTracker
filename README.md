# Personal Expense Tracker

A local relational mobile application built with [Expo](https://expo.dev), React Native, and [`expo-sqlite`](https://docs.expo.dev/versions/latest/sdk/sqlite/) as part of **Mobile Application Development — Practical Tutorial 08: Local Relational Storage with SQLite**.

## Overview

During this lab session, we built a **Personal Expense Tracker** app that stores and manages user expenses locally on the device using an SQLite database initialized via `SQLiteProvider`. The application supports adding, editing, deleting, searching, and category-filtering expenses while calculating real-time spending totals using SQL aggregate queries.

## Features Built

- **SQLite Database Initialization & Schema:** Initializes `expenses.db` on app startup using `SQLiteProvider` and creates the `expenses` table (`id`, `title`, `amount`, `category`, `date`) with `PRIMARY KEY AUTOINCREMENT` and `NOT NULL` constraints via `db.execAsync()`.
- **Parameterized CRUD Operations:** Uses `db.runAsync()` with `?` placeholders and input validation to safely create (`INSERT`), update (`UPDATE`), and delete (`DELETE`) expense records without SQL injection or special-character crashes.
- **Real-Time Filtering, Search & Aggregation:** Uses parameterized `WHERE` and `LIKE` clauses with `db.getAllAsync()` to filter expenses by category (`All`, `Food`, `Transport`, `Bills`, `Other`) and title, and computes dynamic totals via `SUM(amount)` using `db.getFirstAsync()`.
- **Interactive Add & Edit Workflow:** Allows users to add new expenses, tap any existing expense card to populate the form and switch to edit mode (`Update Expense` / `Cancel`), and delete entries with instant UI state synchronization.

## Project Structure

```text
PersonalExpenceTracker/
├── db/
│   └── database.ts        # SQLite initialization, schema, CRUD helpers, filtering & SUM queries
├── src/
│   └── app/
│       ├── _layout.tsx    # Wraps the navigation stack in SQLiteProvider
│       └── index.tsx      # Main Expense Tracker UI, state management & StyleSheet
├── Output_Screens/        # Output screenshots from testing the application
├── package.json
└── README.md