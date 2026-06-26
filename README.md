<h1 align="center">💸 SwiftPort</h1>

<p align="center">
  <b>A sleek, modern digital wallet for sending money, paying bills, and managing transactions — built with React, TypeScript & Tailwind CSS.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite"/>
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind"/>
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License"/>
</p>

---

## ✨ Overview

**SwiftPort** is a fully responsive digital wallet web application that delivers a clean, fintech-grade user experience. It lets users log in, view their balance, send and receive money, transfer funds to linked bank accounts, pay utility bills, and review a complete transaction history — all wrapped in a polished UI with light/dark theme support and smooth animations.

The app is built as a modern single-page application using a component-driven architecture and an in-memory state layer, making it an ideal frontend foundation or portfolio-grade demo for a payments product.

> ⚠️ **Note:** SwiftPort is a frontend demo. Transactions, balances, and authentication run on mock in-memory data (`app-context.tsx`) — no real funds, backend, or payment gateway are involved.

---

## 🚀 Features

- 🔐 **Authentication Flow** — Login & signup pages with protected routes that redirect unauthenticated users.
- 💰 **Dashboard** — At-a-glance wallet balance with quick actions and recent activity.
- 📤 **Send Money** — Transfer funds to recipients with notes, live balance checks, and success feedback.
- 📥 **Receive Money** — Share details to receive payments.
- 🏦 **Bank Transfer** — Move funds to linked bank accounts with pending-status simulation.
- 🧾 **Pay Bills** — Multi-step bill payment for electricity, internet, mobile, cable, water & gas.
- 📊 **Transaction History** — Filterable list of completed, pending, and failed transactions.
- 👤 **Profile Management** — View and manage user details and linked bank accounts.
- 🌗 **Light / Dark Mode** — Theme switching powered by `next-themes`.
- 📱 **Fully Responsive** — Mobile-first layout that scales cleanly to desktop.
- 🎬 **Smooth Animations** — Polished transitions via Framer Motion.
- 🔔 **Toast Notifications** — Real-time feedback for every action.

---

## 🛠️ Tech Stack

| Layer             | Technology                              |
| ----------------- | --------------------------------------- |
| **Framework**     | React 18 + TypeScript                   |
| **Build Tool**    | Vite                                    |
| **Styling**       | Tailwind CSS v4                         |
| **UI Components** | shadcn/ui + Radix UI primitives         |
| **Routing**       | Wouter                                  |
| **State**         | React Context API                       |
| **Forms**         | React Hook Form + Zod validation        |
| **Animations**    | Framer Motion                           |
| **Data Fetching** | TanStack React Query                    |
| **Icons**         | Lucide React + React Icons              |
| **Charts**        | Recharts                                |

---

## 📂 Project Structure

```
swiftport/
├── src/
│   ├── components/
│   │   ├── layout.tsx          # App shell (nav, sidebar, content)
│   │   ├── theme-provider.tsx  # Light/dark theme context
│   │   └── ui/                 # 50+ reusable shadcn/ui components
│   ├── hooks/
│   │   ├── use-mobile.tsx      # Responsive breakpoint hook
│   │   └── use-toast.ts        # Toast notification hook
│   ├── lib/
│   │   ├── app-context.tsx     # Global state: user, transactions, banks
│   │   └── utils.ts            # Helper utilities (cn, etc.)
│   ├── pages/
│   │   ├── login.tsx
│   │   ├── signup.tsx
│   │   ├── dashboard.tsx
│   │   ├── send.tsx
│   │   ├── receive.tsx
│   │   ├── transfer.tsx
│   │   ├── pay-bills.tsx
│   │   ├── history.tsx
│   │   ├── profile.tsx
│   │   └── not-found.tsx
│   ├── App.tsx                 # Routes & providers
│   ├── main.tsx                # App entry point
│   └── index.css               # Theme tokens & global styles
├── package.json
├── tsconfig.json
└── vite.config.ts
```

---

## ⚙️ Getting Started

### Prerequisites
- **Node.js** 18+ and **npm** (or `pnpm` / `yarn`)

### Installation & Run

> 📌 **Important:** This project's `vite.config.ts` requires two environment variables — `PORT` and `BASE_PATH` — or the dev server will refuse to start. The commands below set them inline.

```bash
# 1. Install dependencies
npm install

# 2. Start the dev server (PORT and BASE_PATH are required)
PORT=5173 BASE_PATH=/ npm run dev
```

Then open **http://localhost:5173** in your browser.

On the login screen, just click **Login** to enter the demo as the seeded merchant account.

### Available Scripts

| Command                               | Description                          |
| ------------------------------------- | ------------------------------------ |
| `PORT=5173 BASE_PATH=/ npm run dev`   | Start the Vite dev server            |
| `PORT=5173 BASE_PATH=/ npm run build` | Build for production (`dist/public`) |
| `PORT=5173 BASE_PATH=/ npm run serve` | Preview the production build         |
| `npm run typecheck`                   | Run TypeScript type checking         |

---

## 🐙 Git Bash Commands

Use the following commands in **Git Bash** to initialize the repository and push it to GitHub.

### First-time setup (new repository)

```bash
# Navigate into your project folder
cd swiftport

# Initialize a new Git repository
git init

# Add all files to staging
git add .

# Create your first commit
git commit -m "Initial commit: SwiftPort digital wallet"

# Rename the default branch to main
git branch -M main

# Connect to your GitHub repository (replace with your repo URL)
git remote add origin https://github.com/mtahasirajofficial/swiftport-digital-wallet.git

# Push your code to GitHub
git push -u origin main
```

### Day-to-day workflow (after the first push)

```bash
# Check what has changed
git status

# Stage all changes
git add .

# Commit with a message
git commit -m "Describe your changes here"

# Push to GitHub
git push
```

### Useful extras

```bash
# Create and switch to a new feature branch
git checkout -b feature/new-feature

# Pull the latest changes from the remote
git pull origin main

# View commit history (compact)
git log --oneline --graph --decorate
```

> 💡 Before your first commit, make sure you have a `.gitignore` that excludes `node_modules/`, `dist/`, and local env files. A standard Node `.gitignore` covers this.

---

## 🔮 Future Enhancements

- [ ] Real backend integration (REST / GraphQL API)
- [ ] Persistent storage & real authentication (JWT / OAuth)
- [ ] Payment gateway integration (Stripe / PayPal)
- [ ] QR-code based send & receive
- [ ] Spending analytics and budgeting insights
- [ ] Push & email notifications

---

## 🤝 Contributing

Contributions are welcome! Fork the repo, create a feature branch, commit your changes, and open a pull request.

---

## 📄 License

This project is licensed under the **MIT License**.

---

## 👤 Author

**Muhammad Taha Siraj**

- GitHub: [@mtahasirajofficial](https://github.com/mtahasirajofficial)
- LinkedIn: [mtahasirajofficial](https://www.linkedin.com/in/mtahasirajofficial)

<p align="center">⭐ If you like this project, give it a star!</p>
