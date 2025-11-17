# Dating & Matchmaking Platform

A modern dating and matchmaking web application built with React and Django. This platform enables users to create profiles, discover potential matches through a swipe-based interface, and communicate with their matches through an integrated messaging system.

## Project Overview

This is a full-stack dating application that combines a React frontend (powered by Vite) with a Django REST Framework backend. The platform offers a comprehensive matching experience with user profiles, swipe-based discovery, real-time messaging, and match management features.

### Key Features

- **User Authentication & Profiles**: Secure user registration and login with detailed profile creation
- **Multi-step Onboarding**: Guided profile setup including interests, lifestyle preferences, personality traits, and education
- **Image Management**: Support for multiple profile images per user
- **Swipe-based Matching**: Interactive card stack interface for discovering potential matches (like/nope functionality)
- **Smart Matching Algorithm**: Automatic match creation when two users mutually like each other
- **Real-time Messaging**: Chat system for matched users with conversation management
- **Match Management**: View and manage all your matches in one place
- **Review System**: Users can leave and view reviews/ratings
- **Distance Preferences**: Filter matches based on geographical distance preferences

### Technology Stack

**Frontend:**
- React 19.1.0
- Vite 7.0.3 (build tool with HMR)
- React Router DOM 7.8.0 (routing)
- Tailwind CSS 3.4.17 (styling)
- React Icons 5.5.0 (icon library)
- React Swipeable 7.0.2 (swipe gestures)
- React Toastify 11.0.5 (notifications)

**Backend:**
- Django 5.2.4 (web framework)
- Django REST Framework 3.16.0 (API)
- Django CORS Headers 4.7.0 (cross-origin resource sharing)
- SQLite (database)

### Project Structure

```
myproject/
├── frontend/          # React frontend application
│   ├── src/
│   │   ├── components/   # Reusable UI components
│   │   ├── Home/         # Home and matching components
│   │   ├── Login/        # Authentication and onboarding
│   │   └── Pages/        # Main application pages
│   └── public/           # Static assets
│
└── backend/           # Django backend API
    ├── api/              # Main API application
    ├── users/            # User management app
    │   ├── models.py     # User, Match, Conversation, Review models
    │   └── views.py      # API endpoints
    └── backend_project/  # Django project settings
```

### Getting Started

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

### Development

To start the development server:

```bash
npm run dev
```

To build for production:

```bash
npm run build
```

To preview the production build:

```bash
npm run preview
```

### Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
