## Users
### Sign up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
* When I enter invalid data on the sign-up form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
  * So that I can try again without needing to refill forms I entered valid data into.

### Login 
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /login page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log in form.
* When I enter invalid data on the log in form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
* When I'm on either the /signup or /login pages: 
  * I can click on a Demo User button to log me in and allow me access as a normal user.

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
* While on any page of the site:
  * I can log out of my account and be redirected to a page displaying the login page.

## Restaurants
### Create Restaurant 
* As a logged in user, I want to be able to create a new restaurant 
  * While I am on the /new-restaurant page, I want to be able to add details about the restaurant including:
    * Name of restaurant
    * Type of cuisine
    * Location
    * Price range ($, $$, $$$)
    * Contact details (email, phone number, website, address)
    * Hours of operation 
    * Description 
    * Cover photo / extra photos

### Select Restaurant 
* As a user, I would like to select a restaurant to view the detail page
  * While on the details page or a specific restaurant, I would like to be able to:
    * See the location and contact information
    * See photos 
    * See reviews other users have left 
    * Select a reservation time, and be redirected to the login/signup pages 

### Edit Restaurant 
* As a logged in user, I would like to be able to edit the details of restaurants that I have created
* When on the restaurant edit page:
  * I would like to be able to add reservation times for other users to select 
  * I would like to be able to upload more photos

## Delete Restaurant 
* As a logged in user, I would like to be able to delete a restaurant I have created 
* When on the restaurant page, I would like to have the option to delete the restaurant and be redirected back to the main page 

### Search Restaurants 
* As a user, I would like to be able to search restaurants
* On the home page, I would like a search bar that takes in key words and returns a list of restaurants that relate to the key word

## Reservations 
### Create a Reservation
* As a logged in user, I would like to be able to create a reservation on the restaurant that I have also created 
* On the restaurant page, as the restaurant owner:
  * I would like to create a reservation with a time and number of available seats 
* On the restaurant page, as a customer, I would like to:
  * Select an available reservation slot and reserve the time
  * Select the number of people in my party 

### Edit Reservations 
* As a logged in user, I would like to be able to edit reservations of restaurants that I have created 
* On the reservation page, as the restaurant owner. I would like to be able to:
  * Edit the time of the reservation 
  * Edit the length of the reservation 
  * Edit the number of people per reservation 
* On the reservation page, as a customer, I would like to be able to:
  * Edit the time of my reservation
  * Edit the party number for my reservation 

### Delete Reservations
* As a logged in user, I would like to be able to delete reservations of restaurants that I have created 
* On the reservation page, as the restaurant owner, I would like to be able to:
  * Delete a specified reservation 
  * Ensure that the time is no longer available to reserve
* On the reservation page, as a customer, I would like to be able to:
  * Delete a specified reservation 
  * Ensure that the time is now available to reserve for other customers

## Ratings / Reviews
### Create Review / Rating
* As a logged in user, I would like to create a review for a restaurant 
* When I am on a restaurant page:
  * I would like to see previous reviews left by other users 
  * I would like a space to write my review, and select a rating for the restaurant 
  * I would like to review to populate without reloading the page 
  * If I have selected a rating, but have left no text, I would like the website to import my of validations I failed to pass, and repopulate the form with the valid entries to try again

### Edit Review / Rating
* As a logged in user, I would like to be able to edit reviews that I have already left 
* When I am on the restaurant page:
  * I would like to see my reviews, and have the option to edit them 
  * I would like to be able to edit the text of my reviews, and change my ratings 
  * When I submit the review, I would like the edits to populate on the page without reloading 

### Delete Review / Rating 
* As a logged in user, I would like to be able to delete reviews that I have already left 
* When I am on the restaurant page, I would like the option to delete my previous reviews
  * I would like the deletion to populate without having to reload the page 

## Favorites 
### Create Favorite
* As a logged in user, I would like to be able to select a restaurant to favorite
* I would like a visual indicator that the restaurant is one of my favorites 
* I would like to see my favorite restaurants in a list on my profile 

### Delete Favorite
* As a logged in user, I would like to be able to delete favorites from restaurants 
* I no longer want to see the favorites indicator on the restaurant 
* I would like the restaurant to no longer be in my favorites list 


