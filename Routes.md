# Routes

# HTML
GET / StaticPagesController#root

# API Endpoints

## users

* GET /api/users - returns the user information of displayed listing and for the User Search feature
* POST /api/users - sign up

## session

* POST /api/session - log in
* DELETE /api/session - log out

## listing

* GET /api/listings - returns relevant listings (filtered by data/params)
* GET /api/listings/:id - returns chirp
* POST /api/listings - creates a listing
* PATCH /api/listings/:id - edit a listing
* DELETE /api/listings/:id - remove a listing

## reviews

* POST /api/listings/:listing_id/reviews - Write a review
* DELETE /api/listings/:listing_id/reviews - unlike a chirp

# Frontend Routes

* / - splash page
* /signin
* /signup
* /search/:params - search for a listing, persistent in navbar
* /users/:userId - user profile
* /listing/new - create a listing
* /listing/:listingId - listing show
* /listings/:listingId/edit - edit listing
* /categories - search via pre-set categories