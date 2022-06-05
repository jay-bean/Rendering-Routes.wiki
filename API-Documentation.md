# API Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Users
* A logged in user may edit their own profile without having to cause a refresh or redirect, showing updates and changes on their profile.
    * ``PATCH /api/users/:userId``

## Routes 

* A logged in user may edit an owned route without having to cause a refresh or redirect, showing their changes on the route.
    * ``PATCH /api/routes/:routeId``

## Crags
* A logged in user may edit an owned crag without having to cause a refresh or redirect, showing their changes on the route.
    * ``PATCH /api/crags/:cragId``

## Reviews
* A logged in user may post a brand new review about a route, edit a review, or delete a review without causing a refresh or redirect, showing their new review listed on the route.
    * ``POST /api/reviews``
    * ``PATCH /api/reviews/:reviewId``
    * ``DELETE /api/reviews/:reviewId``
    