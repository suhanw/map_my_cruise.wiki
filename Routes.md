## HTML

* `GET / StaticPagesController#root`

## API Endpoints

### `routes`
* `GET /api/routes` => return the routes created by current user
* `GET /api/routes/:route_id` => show details for one workout
* `POST /api/routes` => create a route
* `PATCH /api/routes/:route_id` => edit a route
* `DELETE /api/routes/:route_id` => delete a route

### `latlng`
* `GET /api/routes/:route_id/latlng` => return LatLng points making up a route
* `POST /api/routes/:route_id/latlng/` => create a LatLng point
* `PATCH /api/routes/:route_id/latlng/:id` => edit an existing LatLng
* `DELETE /api/routes/:route_id/latlng/:id` => remove a LatLng from a route

### `workouts`
* `GET /api/workouts` => return the workouts logged by current user
* `GET /api/workouts/:id` => show details for one workout, which will also fetch the likes
* `POST /api/workouts` => log a workout
* `PATCH /api/workouts/:workout_id` => edit a workout
* `DELETE /api/workouts/:workout_id` => delete a workout

### `comments`
* `GET /api/workouts/:workout_id/comments` => index comments for a given workout
* `POST /api/workouts/:workout_id/comments` => create comment
* `DELETE /api/comments/:comment_id` => delete comment

### `likes`
* `POST /api/workouts/:workout_id/likes` => create like
* `DELETE /api/likes/:like_id` => unlike

### `users`
* `GET /api/users` => returns users for user/friend search
* `POST /api/users` => sign up
* `PATCH /api/users/:user_id` => edit profile 

### `friends`
* `GET /api/users/:user_id/friends` => returns current/pending friends for current user
* `POST /api/users/:user_id/friends` => submit friend request
* `PATCH /api/users/:user_id/friends/:friends_id` => accept friend request


## Frontend Routes
* `/login` => LoginForm
* `/signup` => SignupForm
* `/profile` => edit current user profile
* `/workouts` => DisplayWorkouts
* `/workouts/:workoutId` => ShowWorkout and CommentIndex/CommentForm
* `/workouts/create/` => CreateWorkout
* `/workout/edit/:workoutId` => CreateWorkout (form populated)
* `/routes` => DisplayRoutes
* `/routes/:routeId` => ShowRoute
* `/routes/create` => CreateRoute
* `/routes/edit/:routeId` => CreateRoute (form populated)
* `/friends` => FriendIndex for existing friends
* `/friends/find` => FindFriends and FriendIndex for friend search results and pending friend requests


