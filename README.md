# Real-Time Data Dashboard

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A full-stack application demonstrating real-time data streaming using a Spring Boot WebSocket backend and an Angular frontend. The entire application is containerized using Docker for easy setup and deployment.

## Key Features

*   **Real-Time Communication**: Utilizes WebSockets with STOMP for efficient, bidirectional communication between the server and the client.
*   **Reactive Stack**: Leverages reactive principles for handling continuous data streams.
*   **Secure Backend**: The WebSocket endpoint is secured using Spring Security and JWT authentication.
*   **Dynamic Frontend**: The Angular frontend displays data in real-time using dynamic charts.
*   **State Management**: Implements NgRx for predictable and robust state management on the client side.
*   **Containerized**: Fully containerized with Docker and orchestrated with Docker Compose for a consistent development and production environment.

## Tech Stack

| Area      | Technology                                    |
| --------- | --------------------------------------------- |
| **Backend**   | Java, Spring Boot, Spring Security (JWT), WebSocket (STOMP), Maven |
| **Frontend**  | TypeScript, Angular, NgRx, RxJS, ngx-stompjs, ngx-charts |
| **DevOps**    | Docker, Docker Compose                        |

## Folder Structure

This project uses a monorepo approach to house both the backend and frontend code.

```
/
├── backend/          # Spring Boot Application
├── frontend/         # Angular Application
├── .gitignore
├── docker-compose.yml
└── README.md
```

## Prerequisites

Make sure you have the following tools installed on your machine:
*   [JDK 21+](https://www.oracle.com/java/technologies/downloads/)
*   [Node.js v18+](https://nodejs.org/) & npm
*   [Angular CLI](https://angular.io/cli)
*   [Docker](https://www.docker.com/products/docker-desktop/) & Docker Compose

## Getting Started

### Running with Docker (Recommended)

This is the simplest way to get the application up and running. From the root directory, run:

```bash
docker-compose up --build
```

This command will:
1.  Build the Docker image for the Spring Boot backend.
2.  Build the Docker image for the Angular frontend (using a multi-stage build with Nginx).
3.  Start both containers and connect them.

The application will be available at:
*   **Frontend UI**: `http://localhost:4200`
*   **Backend API**: `http://localhost:8080`

### Running Locally (For Development)

If you prefer to run the services locally without Docker, follow these steps.

**1. Run the Backend (Spring Boot)**

```bash
# Navigate to the backend directory
cd backend

# Install dependencies and run the application
./mvnw spring-boot:run
```
The server will start on `http://localhost:8080`.

**2. Run the Frontend (Angular)**

```bash
# Navigate to the frontend directory in a new terminal
cd frontend

# Install dependencies
npm install

# Run the Angular development server
ng serve
```
The frontend will be available at `http://localhost:4200`. The Angular dev server will automatically proxy requests from `/api` to the backend at `http://localhost:8080` (requires `proxy.conf.json` setup in `angular.json`).

## API & WebSocket Endpoints

*   **REST API for Authentication**:
    *   `POST /api/auth/login`: Authenticate a user and receive a JWT token.
*   **WebSocket Endpoint**:
    *   The main WebSocket endpoint is available at `ws://localhost:8080/ws`.
*   **STOMP Topics**:
    *   Clients subscribe to `/topic/metrics` to receive real-time metric updates.
    *   Clients can send messages to `/app/start` to initiate the data stream (example).

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE.md) file for details.
