# 🤝 Pairr

A skill-based partner matching platform. Discover, connect, and collaborate with like-minded individuals based on exact skill matches, proficiency levels, verified ratings, and real-time availability overlap.

---

## ✨ Key Features

- **🎯 Smart Recommendations**: Ranked matching system based on time overlap (45%), proficiency similarity (20%), and peer ratings (25%).
- **💬 Real-Time Chat**: Integrated 1:1 messaging using WebSockets (STOMP) for instant communication.
- **📅 Availability Matching**: Declare your weekday and weekend availability windows; our sweep-line algorithm calculates accurate overlap with potential partners.
- **📊 Verified Ratings**: Post-collaboration peer feedback directly influences users' future recommendation rankings.
- **🛡️ Secure Pairings**: Strict chat locking ensures you can only message users with whom you have an accepted pairing session.

---

## 🏗️ Architecture & Tech Stack

Pairr is structured as a monorepo containing a decoupled frontend and backend. 

### 🖥️ Frontend (`/frontend`)
A sleek, real-time SPA optimized for speed and modern UX.
- **Core**: React 19, React Router v7
- **Build**: Vite 7
- **Styling**: Tailwind CSS v4 
- **Real-time**: STOMP.js over WebSockets
- **State**: Context API (Auth & Chat)

### ⚙️ Backend (`/backend`)
A robust, scalable REST API and WebSocket server.
- **Core**: Java 17, Spring Boot 3.5.x
- **Database**: PostgreSQL 16 (with Liquibase migrations)
- **Authentication**: Stateless JWT with Role-Based Access Control
- **Real-time**: Spring WebSocket + STOMP
- **Caching**: Caffeine

---

## 🚀 Getting Started

Follow these steps to run the complete Pairr application locally.

### Prerequisites
- [Node.js](https://nodejs.org/) (v18+)
- [Java 17+](https://adoptium.net/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (for the database)

### 1. Start the Backend

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```
2. Start the PostgreSQL database using Docker:
   ```bash
   docker-compose up -d
   ```
3. Run the Spring Boot application:
   ```bash
   ./mvnw spring-boot:run
   ```
   *The API will start on `http://localhost:8080`. Interactive Swagger API docs are available at `http://localhost:8080/swagger-ui.html`.*

### 2. Start the Frontend

1. Open a new terminal and navigate to the frontend directory:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the Vite development server:
   ```bash
   npm run dev
   ```
   *The application will be accessible at `http://localhost:5173`. By default, Vite proxies API requests to the local backend.*

---

## 📖 Deeper Dives

For more granular details on the architecture, testing, and API endpoints, check out the specialized documentation in each module:
- [Backend Documentation](./backend/README.md)
- [Frontend Documentation](./frontend/README.md)

---

## 📄 License
This project is open-source and available for educational and collaborative purposes.
