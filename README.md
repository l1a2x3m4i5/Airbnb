# Airbnb Clone - Booking System (Node.js + Express + MongoDB)

## 📌 Description
This project is a backend-driven Airbnb-like booking system developed using Node.js and Express.  
It allows users to list properties, search stays, and make bookings. APIs are tested using Hoppscotch.

---

## 🚀 Tech Stack
- Node.js
- Express.js
- MongoDB
- Mongoose (ODM)
- REST APIs
- Hoppscotch (API testing)

---

## 🧱 Architecture
- Controllers → Handle requests and responses
- Services → Business logic (booking, validation)
- Models → Mongoose schemas
- Routes → API endpoints

---

## ⚙️ Features
- User registration and login
- Property listing (CRUD operations)
- Booking system
- Search properties
- RESTful API design

---

## 🗄️ Database Design
Collections:
- Users
- Properties
- Bookings

Relationships:
- One user → multiple bookings
- One property → multiple bookings

---

## 🔗 API Testing (Hoppscotch)
- Used Hoppscotch to test all REST APIs
- Verified CRUD operations and responses
- Tested API endpoints with different request types (GET, POST, PUT, DELETE)

---

## ▶️ How to Run
1. Clone the repository  
2. Run `npm install`  
3. Add MongoDB URI in `.env`  
4. Run `npm start`  
5. Open Hoppscotch and test APIs  

---

## 📂 Project Structure
- controllers/
- services/
- models/
- routes/

---

## 👤 Author
Laxmi Shekhappa Bhadrapura
