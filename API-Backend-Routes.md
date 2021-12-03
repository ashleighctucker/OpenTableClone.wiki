# Backend Routes

***

## Restaurants

* As a user of the site, I can see the current Restaurants
* * GET `/restaurants`
* As a user of the site, I can see a single Restaurant
* * GET `/restaurants/:id`
* As a logged in user, can create a new Restaurant entry
* * POST `/restaurants`
* As a logged in user, and if the you originally created the Restaurant, you can edit a Restaurant entry
* * PUT `/restaurants/:id`
* As a logged in user, and if the you originally created the Restaurant, you can delete a Restaurant entry
* * DELETE `/restaurants/:id`




backend:
-restaurants
--CRUD 
-reviews 
--CRUD
-users
--CRU(?)D
-reservations 
--CRUD
-favorites 
--create/delete
-search 
--get`

