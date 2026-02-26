# Prescripto HealthCare

A modern healthcare web application that connects patients with doctors across multiple specialties. Browse doctors, book appointments, and manage your healthcare profile in one place.

---

## Features

- **Doctor discovery** — Browse doctors by specialty (Pediatrics, Neurology, Gynecology, General Practice, Gastroenterology, Dermatology)
- **Appointment booking** — Schedule appointments with selected doctors
- **User accounts** — Login and manage your profile
- **My Appointments** — View and manage your upcoming and past appointments
- **Responsive design** — Built with Tailwind CSS for a consistent experience on desktop and mobile
- **Contact & About** — Learn about the platform and get in touch

---

## Tech Stack

| Category      | Technology                |
|---------------|---------------------------|
| Framework     | React 19                  |
| Build tool    | Vite 7                    |
| Styling       | Tailwind CSS 4            |
| Routing       | React Router 7            |
| HTTP client   | Axios                     |
| Notifications | React Toastify            |

---

## Prerequisites

- **Node.js** 18+ (recommended: 20 LTS)
- **npm** 9+ (or yarn / pnpm)

---

## Getting Started

### 1. Clone the repository

```bash
git clone <repository-url>
cd Prescripto-HealthCare
```

### 2. Install dependencies

```bash
npm install
```

### 3. Start the development server

```bash
npm run dev
```

The app will be available at **http://localhost:5173** (or the port shown in the terminal).

### 4. Build for production

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

---

## Available Scripts

| Command         | Description                    |
|----------------|--------------------------------|
| `npm run dev`  | Start Vite dev server (HMR)    |
| `npm run build`| Create production build        |
| `npm run preview` | Preview production build    |
| `npm run lint` | Run ESLint                     |

---

## Project Structure

```
Prescripto-HealthCare/
├── public/           # Static assets
├── src/
│   ├── assets/       # Images, icons, SVGs
│   ├── components/   # Reusable UI (Navbar, Footer, Banner, etc.)
│   ├── context/      # App-wide state (AppContext)
│   ├── pages/        # Route-level pages
│   ├── App.jsx       # App shell and routes
│   └── main.jsx      # Entry point
├── index.html
├── vite.config.js
└── package.json
```

---

## License

This project is private. All rights reserved.
