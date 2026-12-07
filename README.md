# Budget-wise Vacation Tour Planner

A travel-planning application for discovering tour packages and exploring travel services in India. The project includes a React frontend and an Express/MongoDB API for tour, account, booking, review, hotel, and room data.

## Features

- **Tour discovery:** Browse featured and paginated tour packages, view destination details, prices, distances, group sizes, and ratings.
- **Tour search and reviews:** Search tours and submit a text review with a 1–5 star rating.
- **Bookings:** Submit traveler details, travel date, and guest count for a tour. The booking form displays a service charge and estimated total.
- **Accounts:** Register and log in. Passwords are hashed by the API, and authenticated API requests use JWTs stored in cookies.
- **Stays and hotels:** Explore the stays interface and hotel/property categories. The API includes hotel and room data endpoints.
- **Car-rental pages:** Browse a sample car catalogue, offers, and vehicle details, and view a pickup/drop-off search form.
- **Travel content:** View destination information, galleries, testimonials, services, and blog pages.
- **Responsive interface:** Built with Reactstrap and Bootstrap grid components, with image sliders and gallery layouts.

## Technology stack

| Area | Technologies |
| --- | --- |
| Frontend | React 18, JavaScript, React Router 6 |
| UI and styling | Reactstrap, Bootstrap 5, custom CSS, Remix Icon, Font Awesome |
| Frontend components | React Slick, React Date Range, date-fns, React Responsive Masonry |
| Backend | Node.js, Express 4 (ES modules) |
| Database | MongoDB with Mongoose 7 |
| Authentication | bcryptjs and JSON Web Tokens |

## Project structure

```text
backend/
  controllers/     API request handlers
  models/          Mongoose schemas for users, tours, bookings, reviews, hotels, and rooms
  routes/          Express API routes
  utils/           Authentication middleware and error helper
  index.js         API server and MongoDB connection

frontend/
  public/
  src/
    assets/        Images and local sample data
    component/     Shared UI and page components
    context/       Authentication state
    pages/         Application pages
    router/        React Router configuration
    units/         API URL and utility functions
```

## Requirements

- Node.js and npm
- MongoDB running locally or a MongoDB connection URI

## Run locally

1. Configure the backend environment in `backend/.env`:

   ```env
   PORT=4000
   MONGO_URL=mongodb://127.0.0.1:27017/budget_wise_tour_planner
   JWT_SECRET_KEY=replace_with_a_long_random_secret
   ```

   The frontend currently uses `http://localhost:4000/api/v1` as its API base URL, so keep the backend on port `4000` unless you also update `frontend/src/units/config.js`.

2. In a terminal, install dependencies and start the backend:

   ```powershell
   cd backend
   npm install
   npm start
   ```

3. In a second terminal, install dependencies and start the frontend:

   ```powershell
   cd frontend
   npm install
   npm start
   ```

   The Create React App development server normally opens at `http://localhost:3000`.

4. Add tour and hotel data to MongoDB before using database-backed listings. The repository does not include a database seed script.

## API overview

The API is mounted under `/api/v1`:

| Resource | Base path | Examples |
| --- | --- | --- |
| Authentication | `/auth` | `POST /register`, `POST /login` |
| Tours | `/tours` | List, retrieve, search, featured tours, and tour count |
| Bookings | `/booking` | Create a booking; retrieve bookings through protected endpoints |
| Reviews | `/review` | `POST /:tourId` |
| Users | `/users` | User operations with user/admin authorization middleware |
| Hotels | `/hotels` | List and retrieve hotels, count by city/type, hotel rooms |
| Rooms | `/rooms` | List, retrieve, create, update, and update availability |

## Notes

- Tour, account, booking, review, hotel, and room data is handled by the backend API. Car catalogue and blog content are currently supplied as frontend sample data.
- The booking form records booking details; a payment gateway is not integrated.
- Keep real MongoDB credentials and JWT secrets private. Do not commit populated `.env` files.
- The backend package's `start-dev` script uses `nodemon`; install it separately if you want to use that script.
