# API-Routes

This app uses the following API routes to dynamically update the page to create a modern feeling experience for customers and restaurant owners.

## Reservations

* A logged in user may Update or Delete one of their Reservations, removing or updating it on/from their Reservation list without causing a refresh/redirect.

  * `POST /api/users/:id/reservations/:id`
  * `DELETE /api/users/:id/reservations/:id`

## Reviews

* A logged in user can Add, Update, or Delete a Review of a Restaurant with visible confirmation without causing a refresh/redirect.
  
  * `POST /api/restaurants/:id/reviews`
  * `POST /api/restaurants/:id/reviews`
  * `DELETE /api/restaurants/:id/reviews`