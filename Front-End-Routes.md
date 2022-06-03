# Front End Routes

# Navbar
* Route to Home: ``GET /`` 
    * Home page will look different depending on if user is logged in or not
* Route to sign up form: ``GET /sign-up``
* Route to log in form: ``GET /log-in``
* Redirect back to home after logging out: ``GET /log-out``
* Route to page with all crags: ``GET /crags``
* Route to page with all routes: ``GET /routes``


# ``/sign-up``
This page displays a sign up form
* ``GET /sign-up``
* ``POST /sign-up``

# ``/log-in``
* ``GET /log-in``
* ``POST /log-in``

# ``/users``
* ``GET /users/:id``
* ``PATCH /users/:id``
* ``GET /users/:id/climb-list/:climbListId``
* ``PATCH /users/:id/climb-list/:climbListId``
* ``DELETE /users/:id/climb-list/:climbListId``

# ``/crags``
* ``GET /crags``
* ``GET /crags/:cragId``
* ``POST /crags``
* ``PATCH /crags/cragId``

# ``/routes``
* ``GET /routes``
* ``GET /routes/:routeId``
* ``GET /routes/:routeId/comments``
* ``POST /routes/:routeId/comments``
* ``PATCH /comments/:commentId``
* ``DELETE /comments/:commentId``
