# ChitChat

A full-stack chat application built with React, Node.js, Express, MongoDB, and Socket.IO.

## Features

- User registration and login
- Real-time messaging
- Group conversations
- User profiles
- React-based client and Node.js backend

## Technology

- **Frontend:** React
- **Backend:** Node.js, Express
- **Realtime:** Socket.IO
- **Database:** MongoDB / Mongoose
- **Authentication:** JSON Web Tokens
- **Password hashing:** bcryptjs

## Run locally

### Prerequisites

- Node.js and npm
- MongoDB connection
- Environment configuration for the backend

### Install dependencies

The root package defines the backend start script and a build script that installs frontend dependencies.

```bash
npm install
```

Install frontend dependencies:

```bash
npm install --prefix frontend
```

### Configure environment

Create the backend environment file expected by the server and provide the MongoDB connection string, token secret, and any required port or client settings. Do not commit secrets.

### Start the backend

```bash
npm start
```

For development with automatic restart:

```bash
npm run server
```

### Build the frontend

```bash
npm run build
```

## Repository structure

- `backend/` — API and server-side application
- `frontend/` — React client
- `package.json` — root scripts and backend dependencies

## Screenshots

![ChitChat interface](https://github.com/user-attachments/assets/e24f5e30-64db-43b4-87ff-6ef4680a503a)

![ChitChat conversation view](https://github.com/user-attachments/assets/4aa87ef4-a974-4ce9-b30c-85882407cf2e)

## Live demo

[Open ChitChat](https://chitchat-1-fwze.onrender.com)

