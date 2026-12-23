# Harn.fun — Simple Bill Splitting

**Split bills with friends without the hassle.**

Harn.fun is a web application that makes splitting group expenses easier. Create a bill, add items, assign expenses to people, and calculate how much each person owes — all in one place, without requiring an account or app installation.

🌐 **Live Website:** [https://harn.fun](https://harn.fun)

---

## ✨ Features

- **Bill Splitting** — Create bills and divide expenses among multiple people.
- **Shared Items** — Split shared expenses between selected participants.
- **Automatic Calculations** — Calculate individual totals, VAT, and discounts.
- **Receipt OCR** — Extract item information from receipt images using the Typhoon OCR API.
- **Bill History** — Save and revisit previous bills.
- **Export & Sharing** — Share bill summaries and export results.
- **QR Code** — Generate QR codes for convenient access and sharing.
- **No Registration Required** — Start using the application without creating an account.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React 19, JavaScript, JSX |
| Build Tool | Vite |
| Backend | Node.js, Express 5 |
| Database | Neon PostgreSQL |
| Browser Storage | IndexedDB, Local Storage |
| Image Processing | Sharp |
| OCR Integration | Typhoon API |
| Testing | Node.js Test Runner, Playwright |
| Deployment | Vercel |

## 🏗️ Architecture Overview

Harn.fun uses a client-server architecture.

- **Frontend:** React handles the user interface and bill management experience.
- **Backend:** Node.js and Express provide REST API endpoints and server-side functionality.
- **Database:** Neon PostgreSQL stores visitor analytics and login-attempt records.
- **Local Persistence:** IndexedDB stores bill history in the user's browser, while Local Storage is used for draft and theme preferences.
- **Receipt Processing:** Sharp handles image processing before receipt data is extracted through the Typhoon OCR API.

> Bill data and bill history are stored locally in the user's browser rather than in the central PostgreSQL database.

## 🧪 Testing

The project includes automated tests for core functionality, API behavior, and browser workflows.

Run the test commands:

```bash
# Run the development server
npm run dev

# Build for production
npm run build

# Run lint checks
npm run lint

# Run core, OCR, analytics, and integration tests
npm test

# Run end-to-end tests
npm run test:e2e
```

## 🚀 Getting Started

### Prerequisites

- Node.js
- npm

### Installation

```bash
# Clone the repository
git clone https://github.com/poomarewe/HarnKun.git

# Navigate to the project directory
cd HarnKun

# Install dependencies
npm install

# Start the development server
npm run dev
```

Configure the required environment variables for the backend integrations before running features that depend on external services.

## 🎯 Project Background

Harn.fun started from a simple real-life problem: splitting bills with friends after eating or going out together can be inconvenient, especially when one person pays first.

I built this project to create a simple solution that anyone can use immediately — without registration, downloads, or unnecessary steps.

## 👨‍💻 Developer

**Natthaphum Saninjak**  
Computer Science Student, Kasetsart University

- GitHub: [@poomarewe](https://github.com/poomarewe)
- Live Project: [harn.fun](https://harn.fun)

---

*Built independently as a personal full-stack development project.*
