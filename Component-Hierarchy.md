## Feature 1: Log In and Sign Up

### Intro page before login

* `App`
  * `NavBar`
  * `IntroPage`
  * `Footer`
  
### To sign up

* `App`
  * `NavBar`
  * `SignupForm`
  
### To log in

* `App`
  * `NavBar`
  * `LoginForm`

### Common across all views

* `Root`
  - `App`
    - `NavBar`
    - `ShortcutBar`
    - `MainPage`
    - `Footer`

Note: All other components are rendered inside of MainPage

## Feature 2: Making running routes using map

### To display routes
  * `DisplayRoutes`
    - `SectionNavBar` (can be reused)
    - `RouteIndexContainer`
      - `RouteIndex`
        - `RouteIndexItem`

### To create/edit route
* `CreateRoute` (reuse for edit route)
    - `RouteDetailsForm`
    - `MapSearch`
    - `MapUtility`
    - `Map`

### To show one route
* `ShowRouteContainer`
  * `ShowRoute`
    * `RouteDetails`
      * `RouteMap`
    * `RouteNav`

## Feature 3: Dashboard that tracks completed runs

### To display workouts
* `DisplayWorkoutsContainer`
  * `DisplayWorkouts`
    * `WorkoutIndex`
      * `WorkoutIndexItem`
      
### To create/edit workout
* `WorkoutFormContainer`
  * `CreateWorkout` (reuse for edit workout)

### To show one workout
* `ShowWorkoutContainer`
  * `ShowWorkout`
    * `WorkoutDetails`
    * `WorkoutMap`

## Feature 4: Comments on runs

### To view and add comments on the workout show page
  * `DisplayWorkoutContainer`
    * `DisplayWorkout`
      * `CommentIndexContainer`
        * `CommentIndex`
          * `CommentIndexItem`
          * `CommentForm`


## Feature 5: Friending

### To display friends
* `DisplayFriends`
  * `SectionNavBar`
  * `MyFriends`
    * `FriendIndexContainer`
      * `FriendIndex`
        * `FriendIndexItem`

### To find and add friends
* `DisplayFriends`
  * `SectionNavBar`
  * `FindFriends`
    * `FriendIndexContainer`
      * `FriendIndex` (for friend search results, and pending friends)
        * `FriendIndexItem`