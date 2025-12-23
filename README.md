# 🌍 Countries Explorer App

A modern **Next.js application** that allows users to explore countries, check real-time weather data, and save their favourite countries after logging in.  
Authentication and data storage are handled using **Supabase**, with **Google OAuth** support for seamless login.

---

## ✨ Features

- 🔐 **Authentication**

  - Login & Logout using **Supabase Auth**
  - Google OAuth integration (Google Client Secrets)

- 🌐 **Countries Data**

  - Browse and explore country information
  - Clean and responsive UI built with **React & Next.js**

- ☁️ **Weather Information**

  - Real-time weather data using a **Weather API**
  - Displays current weather for selected countries

- ⭐ **Favourites**
  - Save favourite countries after logging in
  - User-specific favourites stored securely in **Supabase Database**

---

## 🛠️ Tech Stack

### Frontend

- **Next.js**
- **React**
- **MUI**

### Backend & Services

- **Supabase**
  - Authentication (Google OAuth)
  - Database for user favourites
- **Weather API** (for real-time weather data)

---

## 🔑 Authentication Flow

1. User logs in using **Google**
2. Supabase handles OAuth and session management
3. Authenticated users can:
   - Save favourite countries
   - View their saved favourites
4. Users can securely log out at any time

---

## 🗄️ Database

- **Supabase PostgreSQL**
- Stores:
  - User authentication data
  - Favourite countries linked to user accounts

---

## 🚀 Purpose

This project demonstrates:

- Full-stack integration with **Next.js and Supabase**
- Secure authentication using **Google OAuth**
- API integration for real-time data
- User-specific data handling and persistence

---

## 📌 Notes

- Google Client Secrets are securely handled via environment variables
- Supabase provides scalable and secure backend services
- Built as a learning & portfolio project

---

## 👨‍💻 Author

**Mahfuz Shihab**
