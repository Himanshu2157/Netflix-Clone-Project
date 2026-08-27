# Netflix Clone

A basic Netflix-inspired web app built with React and Vite, featuring a homepage with video cards and Firebase-powered authentication.

## Features

- 🏠 Homepage with a Netflix-style layout and hero banner
- 🎬 Video cards for browsing content (videos, not movies)
- ▶️ Dedicated video player page
- 🔐 Login page connected with Firebase Authentication
- 🔔 Toast notifications (via react-toastify)
- 🧭 Client-side routing with React Router

## Tech Stack

- **React 19** — UI library
- **Vite** — build tool & dev server
- **Firebase** — authentication (and likely data storage via Firestore)
- **react-firebase-hooks** — Firebase hooks for React
- **React Router v7** — routing
- **react-toastify** — toast notifications
- **ESLint** — linting

## Getting Started

### Prerequisites

- Node.js (LTS recommended)
- npm
- A Firebase project (for authentication)

### Installation

1. Clone the repository
   ```bash
   git clone https://github.com/<your-username>/netflix-clone.git
   cd netflix-clone
   ```

2. Install dependencies
   ```bash
   npm install
   ```

3. Set up environment variables

   Create a `.env` file in the project root with your Firebase config:
   ```env
   VITE_FIREBASE_API_KEY=your_api_key
   VITE_FIREBASE_AUTH_DOMAIN=your_auth_domain
   VITE_FIREBASE_PROJECT_ID=your_project_id
   VITE_FIREBASE_STORAGE_BUCKET=your_storage_bucket
   VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
   VITE_FIREBASE_APP_ID=your_app_id
   ```

   > ⚠️ Update the variable names above to match how they're actually referenced in your Firebase config file.

4. Run the development server
   ```bash
   npm run dev
   ```

   The app will be available at `http://localhost:5173` (default Vite port).

## Available Scripts

| Command           | Description                          |
|-------------------|---------------------------------------|
| `npm run dev`     | Start the development server          |
| `npm run build`   | Build the app for production          |
| `npm run preview` | Preview the production build locally  |
| `npm run lint`    | Run ESLint on the codebase            |

## Project Structure

```
netflix-clone/
├── public/
│   ├── favicon.svg
│   ├── icons.svg
│   └── netflix_favicon.ico
├── src/
│   ├── assets/            # Images, icons, and card data
│   │   ├── card1.jpg ... card14.jpg
│   │   ├── Cards_data.js
│   │   ├── hero_banner.jpg / hero_title.jpg
│   │   ├── logo.png / netflix_favicon.ico
│   │   └── ...other icons (search, profile, social, etc.)
│   ├── components/
│   │   ├── Footer/
│   │   │   ├── Footer.css
│   │   │   └── Footer.jsx
│   │   ├── Navbar/
│   │   │   ├── Navbar.css
│   │   │   └── Navbar.jsx
│   │   └── TitleCards/
│   │       ├── TitleCards.css
│   │       └── TitleCards.jsx
│   ├── pages/
│   │   ├── Home/
│   │   │   ├── Home.css
│   │   │   └── Home.jsx
│   │   ├── Login/
│   │   │   ├── Login.css
│   │   │   └── Login.jsx
│   │   └── Player/
│   │       ├── Player.css
│   │       └── Player.jsx
│   ├── App.jsx
│   ├── firebase.js        # Firebase config & initialization
│   ├── index.css
│   └── main.jsx
├── .gitignore
├── eslint.config.js
├── index.html
├── package.json
└── vite.config.js
```

## License

This project is for educational purposes only and is not affiliated with Netflix.