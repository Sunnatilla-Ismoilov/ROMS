# ROMS – Restaurant Order Management System

A full-stack web application designed to simplify restaurant operations through digital order management, authentication, and secure online payments.

**Live Demo:** [ROMS – Restaurant Management System](https://roms-frontend.onrender.com/)

## Overview

ROMS is a web-based restaurant management platform that enables restaurant staff to manage customer orders through an intuitive interface. The application provides order management functionality, user authentication, and integrated payment processing.

The project follows a client-server architecture, with a React-based frontend communicating with a REST API built using Node.js and Express.

## Key Features

- **Order Management** – Create, retrieve, update, and delete restaurant orders.
- **Authentication** – Secure user authentication and authorization using Auth0 and JWT.
- **Payment Processing** – Stripe integration for handling online payments and checkout sessions.
- **Image Management** – Cloudinary integration for image storage and management.
- **Responsive Interface** – Modern user interface designed for different screen sizes.
- **REST API** – Backend services for handling application logic and database operations.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React, TypeScript, Vite |
| Styling | Tailwind CSS, shadcn/ui, Radix UI |
| Backend | Node.js, Express.js, TypeScript |
| Database | MongoDB, Mongoose |
| Authentication | Auth0, JWT |
| Payments | Stripe |
| Image Storage | Cloudinary |
| Validation | Zod, Express Validator |

## Project Structure

```text
ROMS/
├── backend/
│   ├── src/
│   ├── package.json
│   └── tsconfig.json
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.ts
│
└── README.md
```

## Getting Started

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm
- MongoDB database
- Auth0 account
- Stripe account
- Cloudinary account

### 1. Clone the Repository

```bash
git clone https://github.com/Sunnatilla-Ismoilov/ROMS.git
cd ROMS
```

### 2. Configure the Backend

```bash
cd backend
npm install
```

Configure the required environment variables in a `.env` file according to the backend configuration.

### 3. Start the Backend

```bash
npm run dev
```

The backend development script also starts a Stripe CLI webhook listener. Make sure Stripe CLI is installed and authenticated.

### 4. Configure the Frontend

Open a new terminal:

```bash
cd frontend
npm install
```

Configure the frontend environment variables for the API endpoint and Auth0 application.

### 5. Start the Frontend

```bash
npm run dev
```

Vite will provide a local development URL in the terminal.

## Architecture

The application uses a client-server architecture:

- **Frontend:** Handles the user interface, navigation, authentication integration, and communication with the backend.
- **Backend:** Provides REST API endpoints, application logic, authentication middleware, and payment processing.
- **Database:** MongoDB stores application data.
- **External Services:** Auth0 manages authentication, Stripe handles payments, and Cloudinary provides image management.

## Future Improvements

- Advanced sales analytics and reporting.
- Inventory and stock management.
- Order status tracking.
- Customer feedback and ratings.
- Multilingual support.

---

**Project:** ROMS – Restaurant Order Management System  
**Repository:** [GitHub](https://github.com/Sunnatilla-Ismoilov/ROMS)  
**Live Application:** [roms-frontend.onrender.com](https://roms-frontend.onrender.com/)
