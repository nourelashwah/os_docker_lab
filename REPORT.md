# OS Lab 5 – Dockerizing a Full-Stack Application

## 1. Project Overview

This project demonstrates how to Dockerize a three-tier full-stack application consisting of:

- **Frontend:** React with Vite.
- **Backend:** Node.js with Express.
- **Database:** MySQL 8.0.

Docker Compose is used to build and run all three services together.

## 2. Project Structure

```text
lab5/
│
├── backend/
│   ├── data/
│   ├── Dockerfile
│   ├── package.json
│   └── server.js
│
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   └── main.jsx
│   ├── Dockerfile
│   ├── index.html
│   └── package.json
│
├── db/
│   ├── Dockerfile
│   └── init.sql
│
├── docker-compose.yml
└── REPORT.md
```

## 3. Dockerfiles

Three Dockerfiles were created:

- **Frontend Dockerfile:** Uses Node.js 20, installs dependencies, and runs the React application using Vite on port 5173.
- **Backend Dockerfile:** Uses Node.js 20, installs dependencies, and runs the Express server on port 3000.
- **Database Dockerfile:** Uses MySQL 8.0 and copies `init.sql` into the initialization directory.

## 4. Docker Compose Configuration

Docker Compose manages the three services:

| Service | Image | Port |
|---|---|---|
| Frontend | nour440/lab5-frontend:latest | 5173 |
| Backend | nour440/lab5-backend:latest | 3000 |
| Database | nour440/lab5-db:latest | 3306 (internal) |

The configuration includes:

- A custom bridge network named `app-network` for communication between containers.
- A named volume `db_data` to persist MySQL data.
- A bind mount connecting `./backend/data` on the host to `/app/data` inside the backend container.
- Environment variables to configure the backend database connection.

## 5. Database Initialization

The `init.sql` script creates the `user_db` database and a `users` table.

It also inserts an initial administrator record:

- Email: admin@oslab.com
- First Name: System
- Last Name: Admin

## 6. Testing and Verification

The application was tested successfully.

### A. Container Status

All three containers were running successfully using:

```bash
sudo docker compose ps
```

### B. Frontend

The React application was accessible through:

```text
http://192.168.1.11:5173
```

The application displayed the users retrieved from the backend.

### C. Backend API

The GET endpoint was tested using:

```bash
curl http://localhost:3000/users
```

It returned the users stored in the MySQL database.

The POST endpoint was also tested by adding new users through the frontend.

### D. Database

MySQL initialized successfully and created the database and users table.

### E. CSV Export

The CSV export functionality was tested through the frontend.

The generated file was successfully saved at:

```text
backend/data/users_dump.csv
```

This verified that the bind mount was working correctly.

### F. Persistent Storage

A named Docker volume was configured for MySQL:

```yaml
volumes:
  - db_data:/var/lib/mysql
```

This allows database data to persist when containers are recreated.

## 7. Docker Hub Images

The three images were successfully pushed to Docker Hub:

- Frontend: https://hub.docker.com/r/nour440/lab5-frontend
- Backend: https://hub.docker.com/r/nour440/lab5-backend
- Database: https://hub.docker.com/r/nour440/lab5-db

## 8. Conclusion

The full-stack application was successfully Dockerized using three separate containers managed by Docker Compose.

The frontend, backend, and database communicate through a custom Docker network. Persistent storage and bind mounting were also configured and tested successfully.