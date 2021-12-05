
***

## Users
### Sign up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page: **_(modal pop up not page for sign up!)_**
    * I would like to be able to enter my email, username, first name, last name, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
* When I enter invalid data on the sign-up form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
  * So that I can try again without needing to refill forms I entered valid data into.

### Login 
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page: **_(will use modal pop up not page log in!)_**
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log in form.
* When I enter invalid data on the log in form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the signup` and login modals to allow me to visit the site as a guest without signing up or logging in.
* When I'm on either the signup or login modals: 
  * I can click on a Demo User button to log me in and allow me access as a normal user.

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
* While on any page of the site:
  * I can log out of my account and be redirected to the splash page.

***

## Restaurants
### Create Restaurant 
* As a logged in user, I want to be able to create a new restaurant 
  * While I am on the `/restaurants/new` page, I want to be able to add details about the restaurant including:
    * Name of restaurant
    * Location
    * Price range ($, $$, $$$) (select field)
    * Phone Number
    * Opening Time (select field)
    * Closing Time (select field)
    * Description 
    * Type of cuisine
    * Cover photo 

### Edit Restaurant 
* As a logged in user, I would like to be able to edit the details of restaurants that I have created
* When on the restaurant edit page, `/restaurants/:restaurantId/edit`: **_(will use modal pop up to edit details, unless to big_**)
  * I would like to be able to change the any of details about my restaurant (contact info, name, hours etc.)

## Delete Restaurant 
* As a logged in user, I would like to be able to delete a restaurant I have created 
* When on the restaurant edit page, `/restaurants/:restaurantId/edit`:
  * I would like to have the option to delete the restaurant and be redirected back to the main page **_(should bring up a modal to confirm that you want to delete the restaurant with a message that it cannot be undone)_**

### Select Restaurant 
* As a user, I would like to view a restaurants details page 
  * While on the details page or a specific restaurant, `/restaurant/:restaurantId`, I would like to be able to:
    * See all of the information about the restaurant 
    * See cover photo or a default photo if no cover photo was provided 
    * See reviews for this restaurant, option to leave a review **_(will pull up a signup modal if not logged in)_**
    * See available reservations for this restaurant, option to book a table if logged in, if not a button to **_pull up a signup modal_**
    * If I am logged in AND the user who created/ "owns" this restaurant, I will see button that links to page to edit the reservations  and other details for the restaurant, also will not have the option to leave a review on my own restaurant

### Search Restaurants 
* As a user, I would like to be able to search restaurants
* On any page, from the navigation bar:
    * I would like a search bar that takes in key words and returns a list of restaurants that relate to the key word (will check name, type of cuisine and description for key word(s))

***

## Reservations (restaurant owners)
### Create a new Reservation
* As a logged in user, I would like to be able to create reservations for the restaurants I own
* On the restaurant edit page, `/restaurants/:restaurantId/edit`: **_(modal for create reservations?)_**
  * I would like to be able to create reservations with time slots and party sizes  

### Edit Reservations 
* As a logged in user, I would like to be able to edit the reservations I previously added to my restaurant 
* On the restaurant edit page, `/restaurants/:restaurantId/edit`: **_(modal pop up for editing a single reservation entry)_**
  * Edit the time of the reservation  
  * Edit the number of people per reservation 

### Delete Reservations
* As a logged in user, I would like to be able to delete reservations I previously added to my restaurant 
* On the restaurant edit page, `/restaurants/:restaurantId/edit`: **_(should pop up confirmation modal if the reservation is booked and provide email of user who booked reservation)_**
  * Delete a specified reservation 
  

## Reservations (customers)
### Book an available Reservation
* As logged in user, I would like to be able to book available reservations:
* On the restaurant page, `/restaurants/:restaurantId`: **_(modal pop up for booking a reservation)_**
  * Select an available reservation slot and reserve the time
  * Select the number of people in my party 
  * Leave an optional note

### Edit Reservations 
* As logged in user, I would like to be able to edit my previously booked reservations:
* On my profile page, `/profile` I would like to be able to: **_(will use modal pop up to edit existing reservation)_**
  * Edit the time of my reservation
  * Edit the party number for my reservation
  * Edit the note for the reservation 

### Delete Reservations
* As a logged in user, I would like to be able to delete reservations of restaurants that I have created 
* On my profile page, `/profile` I would like to be able to: 
  * Delete a specified reservation 

***

## Ratings / Reviews
### Create Review / Rating
* As a logged in user, I would like to be able to create a review for a restaurant (*not the restaurant owner)
* When I am on a restaurant page, '/restaurants/:restaurantId':
  * I would like to see previous reviews left by other users 
  * I would like a space to write my review, and select a rating for the restaurant 
  * I would like to review to populate without reloading the page 

### Edit Review / Rating
* As a logged in user, I would like to be able to edit reviews that I have already left 
* When I am on the restaurant page, `/restaurants/:restaurantId`: **_(modal pop up for edit review)_**
  * I would like to see my reviews, and have the option to edit them 
  * I would like to be able to edit the text of my reviews, and change my ratings 
  * When I submit the review, I would like the edits to populate on the page without reloading 

### Delete Review / Rating 
* As a logged in user, I would like to be able to delete reviews that I have already left 
* When I am on the restaurant page, `/restaurants/:restaurantId`:
  * I would like the option to delete my previous reviews **_(brings up modal confirming delete, that it cannot be undone)_**
  * I would like the deletion to populate without having to reload the page 

***

## Favorites 
### Create Favorite
* As a logged in user, I would like to be able favorite a restaurant
* I would like a visual indicator that the restaurant is one of my favorites 
* I would like to see my favorite restaurants in a list on my profile (or on a favorites page)

### Delete Favorite
* As a logged in user, I would like to be able to delete favorites/ "un-favorite" a restaurant
* I no longer want to see the favorites indicator on the restaurant 
* I would like the restaurant to no longer be in my favorites list 


