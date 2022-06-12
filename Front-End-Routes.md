# Front End Routes

# Navbar
* Route to Home: ``GET /`` 
    * Home page will look different depending on if user is logged in or not
* Route to sign up form: ``GET /sign-up``
* Route to log in form: ``GET /log-in``
* Route to page with all crags: ``GET /crags``
* Route to page with all routes: ``GET /routes``


# ``/sign-up``
This page displays a sign up form.
* ``GET /users/sign-up``
* ``POST /users/sign-up``

# ``/log-in``
This page displays a log in form.
* ``GET /users/log-in``
* ``POST /users/log-in``

# ``/users``
This page displays all users.
* ``GET /users``

# ``/users/:userId``
This page displays a users information.
* ``GET /users/:userId``
* ``PATCH /users/:userId``
* ``DELETE /users/:userId``

# ``/users/:userId/climb-list``
This page displays a users climb list.
* ``GET /users/:userId/climb-list``
* ``POST /users/:userId/climb-list``
* ``PATCH /users/:userId/climb-list``
* ``DELETE /users/:userId/climb-list``

# ``/users/:userId/reviews``
This page displays all the reviews a user made.
* ``GET /users/:userId/reviews``
* ``PATCH /users/:userId/reviews``
* ``DELETE /users/:userId/reviews``

# ``/crags``
This page displays all known crags.
* ``GET /crags``
* ``POST /crags``

# ``/crags/:cragId``
This page displays an individual crag.
* ``GET /crags/:cragId``
* ``PATCH /crags/cragId``

# ``/crags/new``
This page displays a crag post form.
* ``GET /crags/new``

# ``/routes``
This page displays all known routes.
* ``GET /routes``
* ``POST /routes``

# ``/routes/:routeId``
This page displays an individual route.
* ``GET /routes/:routeId``

# ``/routes/add``
This page displays a route post form.
* ``GET /routes/add``

# ``/contact-us``
This page displays the development team's contact information.
* ``GET /contact-us``