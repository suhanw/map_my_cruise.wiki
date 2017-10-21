routes
*  id: int
*   user_id: int # foreign key to users table
*   name: string
*   city: string
*   createDate: date # ActiveRecord datestamp
*   distance: integer
*   elevation: integer
*   privacy: string

workouts
  id: int
  user_id: int # foreign key to users table
  route_id: int # foreign key to routes table
  name: string
  distance: int
  duration: int
  privacy: string

comments
  id: int
  user_id: int # foreign key to users table
  workout_id: int # foreign key to workouts table
  body: text

likes
  id: int
  user_id: int # foreign key to users table
  workout_id: int # foreign key to workouts table

users
  id: int
  fname: string #required
  lname: string #required
  email: string #required, serve as logon ID
  country: string #required
  dob: date #required
  gender: string #required
  password_digest: string
  session_token: string

friend_status
  id: int
  first_user_id: int # foreign key to users table
  second_user_id: int # foreign key to users table
  friend_status: string # yes, pending, no

addresses
  id: int
  user_id: int # foreign key to users table
  description: string # home, office, warehouse, etc
  street: string
  city: string
  state: string
  zipcode: string
  country: string #required