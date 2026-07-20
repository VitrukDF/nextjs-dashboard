# Next.js Dashboard

A work-in-progress invoice management dashboard built while refreshing my Next.js skills with the modern App Router stack.

> **Note:** This project is based on the [Next.js App Router course](https://nextjs.org/learn/dashboard-app) from the official Next.js documentation. I previously worked with Next.js several years ago and am using this project to get up to speed with current patterns (App Router, Server Components, streaming, etc.).

## Why this project

After several years without Next.js in production, I wanted a hands-on way to practice the current ecosystem — not the Pages Router workflow from earlier versions.

## Tech stack

- **Next.js** (App Router)
- **React** + **TypeScript**
- **Tailwind CSS**
- **PostgreSQL** (`postgres` driver)
- **NextAuth.js** (planned)
- **Zod** (planned for form validation)

## Features

### Implemented

- Dashboard layout with responsive sidebar navigation
- Active route highlighting in navigation
- PostgreSQL data access layer
- Reusable UI components (invoices, customers, charts)

### In progress

- Dashboard overview with live metrics
- Invoice CRUD (create, edit, delete)
- Customer listing
- Search, pagination, and filtering
- Authentication

## Getting started

### Prerequisites

- Node.js 18+
- PostgreSQL database (e.g. Vercel Postgres or local)

### Setup

1. Clone the repository
   ```bash
   git clone https://github.com/VitrukDF/nextjs-dashboard.git
   cd nextjs-dashboard
   ```
