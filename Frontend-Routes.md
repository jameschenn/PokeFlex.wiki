## Navbar
* A navbar is displayed across all pages of the app, and contains links to:
  * GET /
  * GET /login
  * GET /sign-up
  * GET /movies
  * GET /watchlists
  * GET /watchlists/watched
  * GET /watchlists/watching
  * GET /watchlists/to-watch

## /movies
 * This page will display all movies in the movie list
   * GET /movies
   
## /movies/:id
  * This page will get the user to a specific movie when clicked
    * Route to specific movie
       * GET /movies/:id
       * POST /movies/:id/reviews/:id
       * PUT /movies/:id/reviews/:id
       * DELETE /movies/:id/reviews/:id

## /watchlists

