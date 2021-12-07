# Backend Routes

***

## Restaurants

* As a user of the site, I can see the current Restaurants
  * GET `/restaurants` (eager load Reviews and Reservations)
* As a user of the site, I can see a single Restaurant (may not be necessary because of Redux tbd)
  * GET `/restaurants/:id`
* As a logged in user, can create a new Restaurant entry
  * POST `/restaurants`
* As a logged in user, and if the you originally created the Restaurant, you can edit a Restaurant entry
  * PUT `/restaurants/:id`
* As a logged in user, and if the you originally created the Restaurant, you can delete a Restaurant entry
  * DELETE `/restaurants/:id`

## Reviews

* As a logged in user, can leave/create a review for a Restaurant 
  * POST `/restaurants/reviews`
* As a logged in user, I can edit my previous reviews
  * PUT `/reviews/:id`
* As a logged in user, I can delete my previous reviews
  * DELETE `/reviews/:id`

## Reservations

* As a restaurant owner, I can create Reservations on my Restaurant 
  * POST `/restaurants/:id/reservations`
* As a restaurant owner, I can edit Reservations on my Restaurant 
  * PUT `/reservations/:id`
* As a restaurant owner, I can delete Reservations on my Restaurant 
  * DELETE `/reservations/:id`
* As a customer, I can reserve a Reservation 
  * PUT `/restaurants/:restaurantId/reservations/:reservationId`
* As a customer, I can edit my Reservation 
  * PUT `/restaurants/:restaurantId/reservations/:reservationId`
* As a customer, I can delete my Reservation (does not actually delete entry in db, flips boolean, removes userID, removes party_size)
  * DELETE `/restaurants/:restaurantId/reservations/:reservationId`
* As a logged in user, I can see my reservations
  * GET `/users/:userId/reservations`

## Favorites

* As a logged in user, I can see my favorite Restaurants
  * GET `/users/:userId/favorites`
* As a logged in user, I can favorite a Restaurant
  * POST `/users/:userId/favorites`
* As a logged in user, I can un-favorite a Restaurant
  * DELETE `/favorites/:id`

## Search

* As a user, I can search for Restaurants
  * GET `/search/:term`

