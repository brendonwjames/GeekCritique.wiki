## Routes

## Home Page

Read the home feed

* GET /home

## Users

Read sign up form

* GET /sign_up

Read log in form

* GET /log_in

Create new user

* POST /new_user

Read user profile page

* GET /users/<int:user_id>

## Games

Read new game form

* GET /new_game_form

Create a game post

* POST /new_game

Delete a game post

* DELETE /games/<int:game_id>

Read a game detail page

* GET /games/game_id

Update a game post

* PUT /games/game_id


## Shelves

View all shelves

* GET /shelves

View a specific shelf

* GET /shelves/<int:shelf_id>

Create a new shelf

* POST /new_shelf

Delete a shelf

* DELETE /shelves/<int:shelf_id>

Update a shelf

* PUT /shelves/<int:shelf_id>

## Review

Read/Create a review

* POST /new_review

Delete a Review

* DELETE /<int:review_id>