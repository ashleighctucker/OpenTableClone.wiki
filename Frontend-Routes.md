# Frontend Routes

## Splash Page
* `/`

## Sign Up (modal)
* `/signup`

## Login (modal)
* `/login`

## Home Page
* `/home`
  * If you are logged in restaurant cards will have favorite buttons 
  * Large search feature on top, do not render search bar in nav 
  * Add hover effect or transform of some kind to restaurant cards (css)


## Restaurant Pages 
* `/restaurants/:restaurantId`
  * This page will render Restaurant info, available reservations, reviews (button to book a reservation, modal pop up) 
  * Conditionally render ability to add reservations to restaurant if you created it

## Add Restaurant (page)
* `/restaurants/new`
  * You can't get here if you aren't logged in

## Edit Restaurant 
* `/restaurants/:restaurantId/edit`
  * Will have the option to edit my restaurant's details (maybe a modal for that?)
  * Will have a button to delete the restaurant (with confirm modal)
  * Will have option to create new available reservations for my restaurant (modal?)


## Search Results
* `/search-results`

## Favorites
* `/favorites`

## User Page
* `/profile`
  * This will render all current reservations, will have option to edit them, which will bring up modal (can also delete them here)
  * Also render favorites, can unfavorite from here (if this doesn't look bad we can get rid of the favorites route potentially)

 We will only require login/signup redirect when trying to book a reservation or leave a review 

## Navbar Notes
  * Logo on left 
  * Search in middle
  * If logged out, log in and sign up buttons on the right
  * If logged in, display first name and link to profile page (maybe like to favorites with a little star icon)
