# User-facing routes

## `/business/signup`

### Sign up page

This page displays a signup form for restaurant owners/managers.

* `GET /signup`
* `POST /signup`

## `/`

### User Landing page

This page shows sign-up and login possibilities. It also shows restaurants, a search bar, and will allow for a modal with a reservation form.

### Business Landing page

This page shows sign-up and login possibilities for businesses. It also shows business experience reviews, photos and selling points.

## `/business/:id`

### Business profile page

This page will show a business page. Business owners will see their restaurants and reviews.

* `GET /business/:id`
* `POST /business/:id`
 
## `/users/:id`

### User profile page

This page will show an individual user's page. Users will see their reservations, experiences, favorites, and a search bar for restaurants.

* `GET /users/:id`
* `POST /users/:id`

### Restaurant page

This page will show an individual restaurant. Users will see the restaurant's name, address, phone number, cuisine type, price range and description. As a user scrolls down the page, a sticky reservation component will scroll with the page. 

* `GET /restaurants/:id`



