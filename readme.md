# Uber Clone 🚖

A full-stack **Uber Clone** built with the **MERN stack** that simulates the core ride-booking flow between **users** and **captains (drivers)**. The application includes authentication, location search, fare estimation, ride creation, captain onboarding, and real-time communication support.

## ✨ Features

### User Features

* User registration and login with JWT authentication
* Secure profile access and logout
* Search pickup and destination locations
* Get route distance/time estimates
* Get fare estimates for different vehicle types
* Create rides from the client

### Captain Features

* Captain registration and login
* Captain profile and logout
* Vehicle details during onboarding
* Ready foundation for accepting and managing rides

### Maps & Ride Features

* Convert address to coordinates
* Distance and travel time estimation between pickup and destination
* Location autocomplete suggestions
* Fare calculation for **auto / car / moto**
* Ride creation endpoint with OTP + ride metadata
* Socket.IO setup for real-time ride communication

---

# 🛠️ Tech Stack

## Frontend

* **React.js**
* **Vite**
* **React Router DOM**
* **Axios**
* **Socket.IO Client**
* **GSAP**
* **@react-google-maps/api**
* **Tailwind CSS**
* **Remix Icons**

## Backend

* **Node.js**
* **Express.js**
* **MongoDB + Mongoose**
* **JWT Authentication**
* **bcrypt**
* **express-validator**
* **Socket.IO**
* **cookie-parser**
* **dotenv**
* **cors**
* **axios**

---

# 📁 Project Structure

```bash
uber-clone/
│
├── Backend/
│   ├── controllers/
│   ├── db/
│   ├── middlewares/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── app.js
│   ├── server.js
│   ├── socket.js
│   └── README.md
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── context/
│   │   ├── pages/
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── README.md
│
└── .gitignore
```

---

# ⚙️ Getting Started

## 1) Clone the repository

```bash
git clone https://github.com/Aqueebkhn/uber-clone.git
cd uber-clone
```

---

# 🔧 Backend Setup

```bash
cd Backend
npm install
```

Create a `.env` file inside the `Backend` folder:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GOOGLE_MAPS_API=your_google_maps_api_key
```

Start the backend server:

```bash
node server.js
```

> If you use nodemon locally:

```bash
npx nodemon server.js
```

---

# 💻 Frontend Setup

Open a new terminal:

```bash
cd frontend
npm install
npm run dev
```

The frontend will typically run on:

```bash
http://localhost:5173
```

---

# 🔐 API Overview

## User Routes

### `POST /users/register`

Register a new user.

**Body**

```json
{
  "fullname": {
    "firstname": "Aqueeb",
    "lastname": "Khan"
  },
  "email": "aqueeb@example.com",
  "password": "123456"
}
```

---

### `POST /users/login`

Login an existing user.

**Body**

```json
{
  "email": "aqueeb@example.com",
  "password": "123456"
}
```

---

### `GET /users/profile`

Get the currently authenticated user profile.

**Headers**

```bash
Authorization: Bearer <token>
```

---

### `GET /users/logout`

Logout the current user and blacklist token.

---

# 🚕 Captain Routes

### `POST /captains/register`

Register a new captain.

**Body**

```json
{
  "fullname": {
    "firstname": "John",
    "lastname": "Doe"
  },
  "email": "captain@example.com",
  "password": "123456",
  "vehicle": {
    "color": "Black",
    "plate": "WB12AB1234",
    "capacity": 4,
    "vehicleType": "car"
  }
}
```

---

### `POST /captains/login`

Login captain account.

### `GET /captains/profile`

Get authenticated captain profile.

### `GET /captains/logout`

Logout captain account.

---

# 🗺️ Maps API

### `GET /maps/get-coordinates`

Get latitude and longitude for an address.

**Example**

```bash
/maps/get-coordinates?address=Kolkata
```

---

### `GET /maps/get-distance-time`

Get travel distance and duration between origin and destination.

**Example**

```bash
/maps/get-distance-time?origin=Kolkata&destination=Howrah
```

---

### `GET /maps/get-suggestions`

Get autocomplete suggestions for location search.

**Example**

```bash
/maps/get-suggestions?input=Salt Lake
```

---

# 🚘 Ride API

### `POST /rides/create`

Create a new ride.

**Headers**

```bash
Authorization: Bearer <token>
```

**Body**

```json
{
  "pickup": "Salt Lake Sector V, Kolkata",
  "destination": "Howrah Station, Kolkata",
  "vehicleType": "car"
}
```

---

### `GET /rides/get-fare`

Get fare estimate for a ride.

**Example**

```bash
/rides/get-fare?pickup=Salt Lake&destination=Howrah
```

**Sample Response**

```json
{
  "auto": 50,
  "car": 75,
  "moto": 40
}
```

---

# 🔄 Real-Time Support

This project includes **Socket.IO** setup in the backend and frontend for real-time communication. It can be used for features such as:

* captain availability updates
* live ride status updates
* real-time ride request handling
* location sync between rider and captain

---

# 📌 Current Status

This project is a strong foundation for a complete ride-booking platform and already includes:

* authentication for users and captains
* map utilities
* fare calculation
* ride creation flow
* frontend + backend separation
* real-time communication setup

Possible next improvements:

* live captain tracking on map
* captain ride acceptance flow
* ride status lifecycle (`requested → accepted → ongoing → completed`)
* payments integration
* ride history dashboard
* admin dashboard
* deployment (Vercel + Render / Railway)

---

# 🚀 Future Improvements

* Live map tracking for both rider and captain
* Ride cancellation flow
* ETA updates in real time
* Payment gateway integration
* Captain dashboard analytics
* Better UI/UX for booking flow
* Notifications and alerts
* Deployment with CI/CD

---

# 🤝 Contributing

Contributions, suggestions, and improvements are welcome.

1. Fork the repository
2. Create a new branch
3. Make your changes
4. Commit and push
5. Open a Pull Request

---

# 📜 License

This project is open-source and available under the **MIT License**.

---

# 👨‍💻 Author

**Aqueeb Khan**

* GitHub: [Aqueebkhn](https://github.com/Aqueebkhn)

If you found this project useful, consider giving it a ⭐ on GitHub.
