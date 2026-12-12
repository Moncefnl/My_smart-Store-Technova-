# Technova — Smart E-Commerce Platform (`My_smart-Store-Technova-`)

A full-stack Arabic e-commerce and multi-store management web application tailored for the Algerian market and Cash-on-Delivery (COD) workflows. Built with React, TypeScript, Vite, and a dedicated `backend` service, the platform enables merchants to create and manage stores and orders while allowing shoppers to browse the public storefront and track orders.

## Live Demo

* **Web Application:** [https://store-technova.vercel.app](https://store-technova.vercel.app)

## Key Features

* **Merchant Portal & Store Management:** Dedicated login and onboarding flow (`أنشئ متجرك الآن` / `تسجيل الدخول`) using email or phone number (`0550112233` or `name@example.com`) and password to manage stores and orders.
* **Public Storefront & Order Tracking:** Allows customers to browse the public catalog (`تصفح المتجر العام` / `زيارة واجهة المتجر العام`) and follow order status.
* **Algeria COD & Shipping Readiness:** Designed around Algerian e-commerce workflows with support for local shipping/delivery integrations and multi-store operations.
* **Full-Stack Architecture:** Separates frontend client code (`src`) from server-side logic (`backend`) with TypeScript and Vite configuration.

## Tech Stack

* **Frontend:** React, TypeScript, Vite
* **Backend:** Dedicated `backend` module/service
* **Tooling & Runtime:** Bun (`bun.lock`), npm, TypeScript (`tsconfig.json`)

## Project Structure

```text
My_smart-Store-Technova-/
├── backend/            # Backend API, server logic, and data/auth services
├── src/                # Frontend React + TypeScript application source code
├── .env.example        # Example environment variables template
├── .gitignore          # Git ignored files and folders
├── bun.lock            # Bun dependency lockfile
├── index.html          # HTML entry point
├── metadata.json       # Project metadata
├── package.json        # Dependencies and scripts
├── tsconfig.json       # TypeScript compiler configuration
└── vite.config.ts      # Vite build and development server configuration
```
##  Getting Started
  Prerequisites
    Node.js (v18+ recommended) or Bun

##  1. Environment Variables
##  Copy .env.example to .env (for frontend and/or backend as applicable) and configure the required environment keys:
    cp .env.example .env
## 2. Installation & Development
## Using Bun:
    bun install
    bun run dev
## Or using npm:
    npm install
    npm run dev
## 3. Production Build
    bun run build
  # or
    npm run build
## Author
## Moncef Boucheloukh — GitHub @Moncefnl
