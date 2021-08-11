# User-facing routes

## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`

### Sign up page

This page displays a signup form for restaurant owners/managers.

* `GET /signup`
* `POST /signup`

## `/customer-signup`

### Customer sign up page

This page displays a signup form for customers

### Sign up page

* `GET /signup`
* `POST /signup`

## `/` or `/restaurants`?

### Landing page

This page shows sign-up and login possibilities. It also shows restaurants, a search bar, and will allow for a modal with a reservation form.

* `GET /` or `/restaurants`?

## `/users/:id`

### Restaurant owner/manager page

This page will show an individual restaurant owner's page. Restaurant owners will see their restaurants and reviews.

* `GET /users/:id`
* `POST /users/:id`
 
## `/customers/:id`

### Customer page

This page will show an individual customer's page. Customers will see their reservations, experiences, favorites, and a search bar for restaurants.

* `GET /users/:id`
* `POST /users/:id`

## `/restaurants`

### Separate from landing?

This page will show all restaurants pulled by a search.

* `GET /restaurants`

## `/restaurants/:id`

### Restaurant page

This page will show an individual restaurant. With links to their webpage?

* `GET /restaurants/:id`

## `/restaurants/:id/new-reservation`

### Reservation page

This page/modal will allow customers to make a new reservation for a restaurant.

* `GET /restaurants/:id/new-reservation`
* `POST /restaurants/:id/new-reservation`

