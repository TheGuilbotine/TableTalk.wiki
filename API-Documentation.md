# API-Routes

This app uses the following API routes to dynamically update the page to create a modern feeling experience for customers and restaurant owners.

## Reservations

* A logged-in user may Book, Update or Delete a Reservation, removing or updating it on/from their Reservation list without causing a refresh/redirect.

  * `POST /api/users/:id/reservations/`
  * `PUT /api/users/:id/reservations/:id`
  * `DELETE /api/users/:id/reservations/:id`

## Restaurants

* A logged-in business can Add, Update, or Delete a Restaurant with visible confirmation without causing a refresh/redirect.
  
  * `POST /api/businesses/:id/restaurants`
  * `PUT /api/businesses/:id/restaurants/:id`
  * `DELETE /api/businesses/:id/restaurants/:id`

## Restaurant Reviews

* A logged-in user can Add, Update, or Delete a Review of a Restaurant with visible confirmation without causing a refresh/redirect.
  
  * `POST /api/restaurants/:id/reviews`
  * `PUT /api/restaurants/:id/reviews/:id`
  * `DELETE /api/restaurants/:id/reviews/:id`

