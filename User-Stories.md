## Users


### User Sign Up

* As an unregistered and unauthorized customer, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the home page:
    * I would like to be able to click "Sign Up" in the navbar to enter my first name, last name, email, birthday, gender, and preferred password on a clearly laid out form in a modal.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.


### Business Sign Up

* As an unregistered and unauthorized business, I want to be able to sign up for the website via a signup form.
  * When I'm on the `/business/signup` page:
    * I would like to be able to enter either my first name and last name or business name, email, preferred password, restaurant name, restaurant address, restaurant phone number, restaurant cuisine(type), restaurant price range, and restaurant description on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.


### User Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the home page:
    * I would like to be able to enter my email and password on a clearly laid out form in a modal
    * I would like the website to log me in upon successful completion of the login form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Business Log in

* As a registered and unauthorized business, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/business` page:
    * I would like to be able to enter my email and password on a clearly laid out form in a modal.
    * I would like the website to log me in upon successful completion of the login form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.


### Demo Customer

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal customer.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.


### Viewing Restaurants as Business

* As a logged-in business, I want to be able to view my restaurants on my profile.
  * When I'm on the `/business/:id/restaurants` page:
    * I can view my active restaurants and their reservations.
      * So that I can manage and/or create new restaurants.


### Updating Restaurant

* As a logged-in business, I want to be able to edit my restaurant's information.
  * When I'm on the `/business/:id/restaurants/:id` page:
    * I can click "Edit" to make permanent changes to my restaurant's information.


### Deleting Restaurant

* As a logged-in business, I want to be able to delete a restaurant.
  * When I'm on the `/business/:id/restaurants/:id` page:
    * I can click "Delete" to permanently delete a restaurant upon confirmation.


### Log Out

* As a logged-in user/business, I want to log out via an easy-to-find logout button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the homepage.
      * So that I can easily log out to keep my information secure.


## Reservations


### Create Reservation

* As a logged-in user, I want to be able to book a reservation for a restaurant.
  * When I'm on the `/restaurants/:id/` page:
    * I can add the date, time, number of guests and if I would like to share my table to receive a reward.


### Viewing Reservation

* As a logged-in user, I want to be able to view my open and past reservations on my profile.
  * When I'm on the `/users/:id` page:
    * I can view my past reservations and future reservations.
      * So that I can cancel or edit my future reservations.


### Updating Reservation

* As a logged-in user, I want to be able to edit my number of guests if necessary while viewing my reservation.
  * When I'm on the `/users/:id` page:
    * I can click "Edit" to make permanent changes to the number of guests to my reservation.


### Cancelling Reservation

* As a logged-in user, I want to be able to cancel my reservation.
  * When I'm on the `/users/:id` page:
    * I can click "Cancel" to permanently cancel a reservation I have created.


## Reviews

### Restaurant Reviews


### Viewing Reviews

* As a logged-in or logged-out user, I want to be able to view restaurant reviews on the restaurant's page.


### Creating Reviews

* As a logged-in user, I want to be able to write a review about a restaurant.
  * When I'm on the `/restaurants/:id` page:
    * I can add my rating and a comment for the restaurant.


### Updating Reviews

* As a logged-in user, I want to be able to edit my rating and comment that I have written about a restaurant.
  * When I'm on the `/restaurants/:id` page:
    * I can click "Edit" to make permanent changes to my review.


### Deleting Reviews

* As a logged-in user, I want to be able to delete my review.
  * When I'm on the `/restaurants/:id` page:
    * I can click "Delete" to permanently delete a review I have created upon confirmation.


### TableTalk Experience Reviews (BONUS)


### Creating Reviews

* As a logged-in user, I want to be able to write a review about my experience using TableTalk.
  * When I'm on the `/customers/:id` page:
    * I can add a comment for my experience using TableTalk.

* As a logged-in business, I want to be able to write a review about my experience using TableTalk.
  * When I'm on the `/business/:id` page:
    * I can add a comment for my experience using TableTalk.


## Search

### Restaurant Search

* As a logged-in or logged-out user, I want to be able to search for restaurants.
  * When I'm on the `/restaurants` page (or will it be on the `/homepage`?):
    * I can search type in a search bar to find restaurants by name, cuisine, city, country, and price range.


## Point System

### User Points

* As a logged-in, active, and table-sharing user, I want to be able to accumulate points.
  * When I'm on the `/users/:id` page:
    * I will be able to see the points I have accumulated by sharing my table.
    * These points will be redeemable at participating restaurants.


## Favorites

### Create Favorite Restaurants

* As a logged-in user I want to be able to mark a restaurant as a Favorite.
  * When I'm on the `/users/:id` page:
    * I will be able to see my favorite restaurants.

### Delete Favorite Restaurants

* As a logged-in user I want to be able to unmark a restaurant as a Favorite.
  * When I'm on the `/users/:id` page:
    * I will be able to see that the favorite restaurant no longer exists.

