<div align="center">

<img src="https://raw.githubusercontent.com/harsh589/Travel-Trove/main/frontend/src/assets/images/logo.png" alt="Travel Trove Logo" width="120" onerror="this.style.display='none'" />

# 🌍 Travel Trove

### _Discover. Explore. Book your next adventure._

A modern **full-stack MERN** travel booking platform where users can explore tours, read & write reviews, and book their dream trips — all with secure authentication and a beautiful, responsive interfaces.

<br />

<!-- Tech Badges -->
![React](https://img.shields.io/badge/React-18.2-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-4.19-000000?style=for-the-badge&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.2-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

<br />

<!-- Status Badges -->
![Stars](https://img.shields.io/github/stars/harsh589/Travel-Trove?style=social)
![Forks](https://img.shields.io/github/forks/harsh589/Travel-Trove?style=social)
![License](https://img.shields.io/badge/license-ISC-blue?style=flat-square)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)
![Repo Size](https://img.shields.io/github/repo-size/harsh589/Travel-Trove?style=flat-square)
![Last Commit](https://img.shields.io/github/last-commit/harsh589/Travel-Trove?style=flat-square)

<br />

[🚀 Live Demo](#) · [🐛 Report Bug](https://github.com/harsh589/Travel-Trove/issues) · [✨ Request Feature](https://github.com/harsh589/Travel-Trove/issues)

</div>

<br />

---

## 📑 Table of Contents

<details>
<summary>Click to expand</summary>

- [🌟 Overview](#-overview)
- [✨ Features](#-features)
- [🖼️ Screenshots](#️-screenshots)
- [🏗️ Architecture](#️-architecture)
- [🛠️ Tech Stack](#️-tech-stack)
- [📂 Project Structure](#-project-structure)
- [🚀 Getting Started](#-getting-started)
- [🔑 Environment Variables](#-environment-variables)
- [📡 API Endpoints](#-api-endpoints)
- [📜 Available Scripts](#-available-scripts)
- [🧭 Roadmap](#-roadmap)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [👤 Author](#-author)
- [🙏 Acknowledgements](#-acknowledgements)

</details>

---

## 🌟 Overview

**Travel Trove** is a complete tour booking web application built on the **MERN stack** (MongoDB, Express, React, Node.js). It lets travellers browse featured tours, filter by destination, view rich details with photos and reviews, and securely book trips after signing in.

The project is split into two independent apps:

- **`frontend/`** — A React SPA styled with Bootstrap, Reactstrap & Remix Icons, featuring carousels, masonry galleries, and a smooth booking flow.
- **`backend/`** — A RESTful Express API backed by MongoDB (Mongoose), with JWT-based authentication and cookie sessions.

---

## ✨ Features

### 👤 For Travellers
- 🔐 **Secure Authentication** — Register & login with hashed passwords (bcrypt) and JWT tokens.
- 🏝️ **Explore Tours** — Browse all tours with pagination and featured highlights.
- 🔎 **Smart Search** — Find tours by city, distance, and max group size.
- 📄 **Detailed Tour Pages** — Photos, description, price, location, and group size at a glance.
- ⭐ **Ratings & Reviews** — Read and submit reviews for tours.
- 🧾 **Easy Booking** — Book a tour and get a friendly confirmation (Thank You) page.
- 📱 **Fully Responsive** — Optimized experience across mobile, tablet, and desktop.

### 🛠️ Under the Hood
- 🧩 **RESTful API** — Clean, versioned routes (`/api/v1/...`).
- 🍪 **Cookie + JWT Auth** — Secure session handling with `cookie-parser`.
- 🗄️ **MongoDB + Mongoose** — Schema-driven models for Tours, Users, Reviews & Bookings.
- 🌐 **CORS Enabled** — Configured for secure cross-origin requests with credentials.
- ⚛️ **Context API** — Global auth state management on the frontend.

---



## 🏗️ Architecture

```mermaid
graph LR
    A[React Frontend<br/>Bootstrap + Reactstrap] -->|REST API /api/v1| B[Express Server]
    B --> C[(MongoDB<br/>Mongoose)]
    B -->|JWT + Cookies| A
    subgraph Backend
      B
      C
    end
    subgraph Client
      A
    end
```

**Data Models:** `Tour`, `User`, `Review`, `Booking`
**API Resources:** `auth`, `tours`, `users`, `reviews`, `bookings`

---

## 🛠️ Tech Stack

<table>
<tr>
<td align="center" width="50%">

### 🎨 Frontend
- [React 18](https://react.dev/)
- [React Router DOM v6](https://reactrouter.com/)
- [Bootstrap 5](https://getbootstrap.com/) + [Reactstrap](https://reactstrap.github.io/)
- [React Slick](https://react-slick.neostack.com/) (carousels)
- [React Responsive Masonry](https://www.npmjs.com/package/react-responsive-masonry)
- [Remix Icon](https://remixicon.com/)

</td>
<td align="center" width="50%">

### ⚙️ Backend
- [Node.js](https://nodejs.org/) + [Express 4](https://expressjs.com/)
- [MongoDB](https://www.mongodb.com/) + [Mongoose 8](https://mongoosejs.com/)
- [JSON Web Token](https://jwt.io/)
- [bcrypt.js](https://github.com/dcodeIO/bcrypt.js)
- [cookie-parser](https://github.com/expressjs/cookie-parser)
- [CORS](https://github.com/expressjs/cors) · [dotenv](https://github.com/motdotla/dotenv)

</td>
</tr>
</table>

---

## 📂 Project Structure

```text
Travel-Trove/
├── backend/
│   ├── controllers/        # Business logic (tours, users, auth, reviews, bookings)
│   ├── models/             # Mongoose schemas
│   │   ├── Tour.js
│   │   ├── User.js
│   │   ├── Review.js
│   │   └── Booking.js
│   ├── routes/             # Express route definitions
│   │   ├── auth.js
│   │   ├── tours.js
│   │   ├── users.js
│   │   ├── reviews.js
│   │   └── bookings.js
│   ├── utils/              # Helpers (e.g. token generation)
│   ├── index.js            # Server entry point
│   └── package.json
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/         # Images & static media
│   │   ├── components/     # Reusable UI components
│   │   ├── context/        # Auth context provider
│   │   ├── hooks/          # Custom hooks (e.g. useFetch)
│   │   ├── pages/          # Home, Tours, TourDetails, Login, Register, ThankYou...
│   │   ├── router/         # App routes
│   │   ├── services/       # API service helpers
│   │   ├── shared/         # Shared components
│   │   ├── styles/         # CSS
│   │   ├── utils/          # Config (e.g. BASE_URL)
│   │   ├── App.js
│   │   └── index.js
│   └── package.json
│
└── README.md
```

---

## 🚀 Getting Started

Follow these steps to run **Travel Trove** locally.

### ✅ Prerequisites

- [Node.js](https://nodejs.org/) (v16+ recommended)
- [MongoDB](https://www.mongodb.com/) (local or [Atlas](https://www.mongodb.com/atlas))
- npm or yarn

### 📥 1. Clone the repository

```bash
git clone https://github.com/harsh589/Travel-Trove.git
cd Travel-Trove
```

### ⚙️ 2. Setup the Backend

```bash
cd backend
npm install

# create a .env file (see Environment Variables below)
npm run start-dev     # runs with nodemon
# or
npm start
```

The API will start on **http://localhost:8000** (or your `PORT`).

### 🎨 3. Setup the Frontend

Open a new terminal:

```bash
cd frontend
npm install
npm start
```

The app opens at **http://localhost:3000** 🎉

---

## 🔑 Environment Variables

Create a `.env` file inside the **`backend/`** folder:

```env
PORT=8000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET_KEY=your_jwt_secret
```

> ⚠️ **Security note:** A `.env` file appears to be committed in this repo. It's strongly recommended to **remove it from version control**, rotate any exposed secrets, and add `.env` to your `.gitignore`.

You may also want to configure the API base URL on the frontend (commonly in `frontend/src/utils/config.js`):

```js
export const BASE_URL = "http://localhost:8000/api/v1";
```

---

## 📡 API Endpoints

Base URL: `http://localhost:8000/api/v1`

### 🔐 Auth — `/auth`
| Method | Endpoint      | Description         |
| ------ | ------------- | ------------------- |
| POST   | `/register`   | Register a new user |
| POST   | `/login`      | Login & receive JWT |

### 🏝️ Tours — `/tours`
| Method | Endpoint                          | Description               |
| ------ | --------------------------------- | ------------------------- |
| GET    | `/`                               | Get all tours (paginated) |
| GET    | `/:id`                            | Get a single tour         |
| POST   | `/`                               | Create a tour             |
| PUT    | `/:id`                            | Update a tour             |
| DELETE | `/:id`                            | Delete a tour             |
| GET    | `/search/getTourBySearch`         | Search tours              |
| GET    | `/search/getFeaturedTours`        | Get featured tours        |
| GET    | `/search/getTourCount`            | Get total tour count      |

### 👥 Users — `/users`
| Method | Endpoint | Description        |
| ------ | -------- | ------------------ |
| GET    | `/`      | Get all users      |
| GET    | `/:id`   | Get a single user  |
| PUT    | `/:id`   | Update a user      |
| DELETE | `/:id`   | Delete a user      |

### ⭐ Reviews — `/review`
| Method | Endpoint  | Description               |
| ------ | --------- | ------------------------- |
| POST   | `/:tourId`| Create a review for tour  |

### 🧾 Bookings — `/booking`
| Method | Endpoint | Description        |
| ------ | -------- | ------------------ |
| POST   | `/`      | Create a booking   |
| GET    | `/:id`   | Get a single booking |
| GET    | `/`      | Get all bookings   |

---

## 📜 Available Scripts

### Backend (`/backend`)
| Command | Description |
| ------- | ----------- |
| `npm start` | Runs the server with Node |
| `npm run start-dev` | Runs the server with Nodemon (auto-reload) |

### Frontend (`/frontend`)
| Command | Description |
| ------- | ----------- |
| `npm start` | Runs the React dev server |
| `npm run build` | Builds the app for production |
| `npm test` | Runs the test suite |

---

## 🧭 Roadmap

- [ ] 💳 Integrate online payments (Stripe / Razorpay)
- [ ] 🔍 Advanced filters (price range, rating, category)
- [ ] 🗺️ Map integration for tour locations
- [ ] 👤 User dashboard with booking history
- [ ] 🛡️ Admin panel for managing tours & bookings
- [ ] 📧 Email confirmation on booking
- [ ] 🌙 Dark mode

---

## 🤝 Contributing

Contributions make the open-source community amazing! Any contributions you make are **greatly appreciated**. 💜

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the **ISC License**. See the `LICENSE` file for more information.

> ℹ️ _No `LICENSE` file exists in the repo yet — consider adding one to make the terms official._

---

## 👤 Author

**Harsh** — [@harsh589](https://github.com/harsh589)

⭐ If you like this project, don't forget to give it a star!

---

## 🙏 Acknowledgements

- [Create React App](https://create-react-app.dev/)
- [Bootstrap](https://getbootstrap.com/) & [Reactstrap](https://reactstrap.github.io/)
- [Remix Icon](https://remixicon.com/)
- [React Slick](https://react-slick.neostack.com/)
- [MongoDB](https://www.mongodb.com/) & [Mongoose](https://mongoosejs.com/)

<div align="center">

<br />

**Made with ❤️ using the MERN Stack**

⭐ _Star this repo if it helped you!_ ⭐

</div>
