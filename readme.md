# 💬 Vedaz iMessage Clone - Full Stack Realtime Chat App

Welcome to the **iMessage Clone**! This is a comprehensive, production-ready real-time chat application built using the MERN stack. It features seamless instant messaging, secure authentication, media sharing, and a highly customizable user interface with dynamic themes and typing sounds.

---

## ✨ Key Features

*   **⚡ Real-Time Communication:** Instant messaging and real-time "Online/Offline" status updates powered by **Socket.io**.
*   **🔐 Secure Authentication:** Seamless user login/signup and session management using **Clerk** (Email & Google Auth).
*   **🖼️ Media Uploads:** Optimized image and video sharing handled by **ImageKit** with Multer for middleware processing.
*   **🎨 Highly Customizable UI:** 
    *   Toggle between Light and Dark mode.
    *   Choose from 11 beautiful UI color themes powered by **HeroUI** and **Tailwind CSS**.
    *   Select from 13 custom chat wallpapers.
*   **🔊 Interactive Experience:** Satisfying, toggleable keyboard typing sounds (settings persist via **Zustand** local storage).
*   **🗄️ Robust Data Management:** Efficient database schemas and aggregation pipelines using **MongoDB** & **Mongoose**.
*   **🌐 Monolith Deployment:** Optimized structure ready for monolith deployment on platforms like Render using Docker.

---

## 🛠️ Tech Stack

### Frontend
*   **React.js (Vite)** - Lightning-fast UI rendering.
*   **Tailwind CSS & HeroUI** - Modern, responsive styling and pre-built components.
*   **Zustand** - Lightweight global state management.
*   **React Router** - Seamless page navigation.
*   **Axios** - API requests.

### Backend
*   **Node.js & Express.js** - Robust server architecture.
*   **MongoDB & Mongoose** - NoSQL database and object modeling.
*   **Socket.io** - WebSockets for real-time bidirectional event handling.
*   **Clerk Webhooks** - Syncing authenticated users with the database.

---

## 🚀 Getting Started

Follow these steps to clone the repository, set up your environment, and run the project locally.

### 1. Prerequisites
Before you begin, ensure you have the following installed on your machine:
*   [Node.js](https://nodejs.org/) (v18 or higher recommended)
*   [Git](https://git-scm.com/)
*   A [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) Cluster URI.
*   API Keys from [Clerk](https://clerk.com/) and [ImageKit](https://imagekit.io/).

### 2. Clone the Repository
Open your terminal and run the following commands to clone the project and navigate into the directory:

```bash
git clone [https://github.com/Krishnashivhare007/imessage.git](https://github.com/Krishnashivhare007/imessage.git)
cd imessage
```

### 3. Install Dependencies
This project has separate `frontend` and `backend` directories. You need to install packages for both.

**For Backend:**
```bash
cd backend
npm install
```

**For Frontend:**
```bash
cd ../frontend
npm install
```

---

## 🔐 Environment Variables

You must create `.env` files in both the `frontend` and `backend` root directories. **Do not place them inside the `src` folders.**

### Backend (`backend/.env`)
Create a `.env` file in the `backend` folder and add the following keys:

```env
PORT=8000
NODE_ENV=development

# MongoDB Connection String
MONGO_URI=mongodb+srv://<username>:<password>@cluster0...

# Clerk Authentication Keys
CLERK_PUBLISHABLE_KEY=pk_test_...
CLERK_SECRET_KEY=sk_test_...
CLERK_WEBHOOK_SIGNING_SECRET=whsec_...

# ImageKit Keys
IMAGEKIT_PRIVATE_KEY=private_...

# Frontend URL for CORS
FRONTEND_URL=http://localhost:5173
```

### Frontend (`frontend/.env`)
Create a `.env` file in the `frontend` folder and add your Clerk Publishable Key:

```env
VITE_CLERK_PUBLISHABLE_KEY=pk_test_...
```

---

## 🏃‍♂️ Running the Application Locally

Once dependencies are installed and environment variables are set, you can start the development servers.

**1. Start the Backend Server**
Open a terminal, navigate to the backend folder, and run:
```bash
cd backend
npm run dev
```
*(You should see "Server is up and running" and "MongoDB connected" in the console).*

**2. Start the Frontend Server**
Open a second terminal window, navigate to the frontend folder, and run:
```bash
cd frontend
npm run dev
```
*(The frontend will be accessible at `http://localhost:5173`).*

---

## 🌱 Seeding the Database (Optional)
If you want to populate your database with dummy users to test the chat UI immediately, you can run the provided seed script. 

Ensure your backend server is running, then execute:
```bash
cd backend
npm run db:seed
```
Refresh your frontend, and you will see the test users in your "Users" tab!

---

## 🐛 Common Troubleshooting

*   **Empty Chat/User List (404 Errors):** If your user list is empty, it means your Clerk Webhook is not syncing the newly signed-up user to MongoDB. Ensure your `CLERK_WEBHOOK_SIGNING_SECRET` is correct. If testing locally, you may need to manually insert your Clerk ID into the MongoDB `users` collection to pass the auth middleware.
*   **Infinite Loading Screen:** Double-check that your `frontend/.env` file is in the root of the `frontend` folder (not inside `src`) and that the Vite server was restarted after creating it.

---
