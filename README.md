# React + TypeScript + Vite Starter

A clean, scalable starter template for building modern React applications using **Vite** and **TypeScript**.

This template is designed to be:
- simple to start
- easy to scale
- opinionated enough to stay clean
- flexible enough for any project

&nbsp;

## ✨ Features

- ⚡ Vite
- ⚛️ React
- 🔷 TypeScript
- 🧹 ESLint
- 🧭 Path aliases (`@/`)
- 🗂️ Scalable folder structure
- 🧪 Ready for real projects

&nbsp;

## 🚀 Getting Started

### 1. Use the template

Click **"Use this template"** on GitHub  
or clone directly:

```bash
git clone https://github.com/EssYassine/react-ts-vite-starter.git
cd react-ts-vite-starter
```

### 2. Install dependencies

```bash
npm install
```

### 3. Start the development server

```bash
npm run dev
```

The app will be available at: http://localhost:5173

&nbsp;

## 📁 Project Structure

```txt
src/
├─ assets/        # Images, icons, fonts
├─ components/    # Reusable UI components
├─ hooks/         # Custom React hooks
├─ services/      # Business logic, API, utils
├─ types/         # Global TypeScript types
├─ styles/        # Global styles, themes
├─ App.tsx
├─ main.tsx
└─ index.css
```

&nbsp;

## 🧠 Architecture Principles

- UI only in components

- Logic only in hooks and services

- No business logic in UI components

- Global types live in types

- Absolute imports via @/ 

    - Exemple : `import Header from "@/components/Header";`

&nbsp;

## 🛠️ Available Scripts

```bash
npm run dev      # Start dev server
npm run build    # Build for production
npm run preview  # Preview production build
npm run lint     # Run ESLint
```

&nbsp;

## 🌱 Environment Variables

Create a `.env` file based on the example:

```bash
cp .env.example .env
```

Exemple: 

```env
VITE_APP_NAME=MyApp
```

&nbsp;

## 🧩 Customization

This starter is intentionally minimal.

You can easily add:

- a UI library (MUI, Chakra, Tailwind, etc.)

- routing (React Router)

- state management

- testing

- feature-based architecture

&nbsp;

## 📦 Recommended Conventions

- Components → PascalCase

- Hooks → useSomething

- Types → PascalCase

- Services → camelCase

&nbsp;

## 📄 License

This project is free to use and modify.