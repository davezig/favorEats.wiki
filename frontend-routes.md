User-facing routes

# `/login`

### Log in page
This page displays a log in form
* `GET /login`
* `POST /login`

# `/signup`
This page displays a signup form.
### Sign up page
* `GET /signup`
* `POST /signup`

# `/`
This page displays the user's restaurant list
* `GET /`
* `PUT /restaurants/:id` - to update comments or ratings
* `DELETE /comments/:id` - to delete 

# `/restaurants`
* `GET /restaurants`
* `GET /restaurants/:id`
* `POST /restaurants/:id/comments`
* `DELETE /comments/:id`