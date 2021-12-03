# Frontend Routes

## Splash Page
* `/`

## Sign Up (modal)
* `/signup`

## Login (modal)
* `/login'

## Home Page
* `/home`
* * If you are logged in restaurant cards will have favorite buttons 

## Restaurant Pages (customer)
* `/restaurant/:restaurantId`
* * This page will render Restaurant info, available reservations, reviews (button to book a reservation, modal pop up) 
* * Conditionally render ability to add reservations to restaurant if you created it

## Add Restaurant (page)
* `/restaurants/new`

## Search Results
* `/search-results`

## Favorites
* `/favorites`

## User Page
* `/profile`
* * This will render all current reservations, will have option to edit them, which will bring up modal (can also delete them here)
* * Also render favorites, can unfavorite from here (if this doesn't look bad we can get rid of the favorites route potentially)

