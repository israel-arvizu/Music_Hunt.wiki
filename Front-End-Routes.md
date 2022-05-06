# FRONT-END ROUTES

## User-facing routes

### Log-In Page
Displays a log-in form

Path: ```/login```

Routes:
get /login - Log-in form display
post /login - Log-in form submission

### Sign-Up Page
Displays a sign up form

Path: /signup

Routes:
get /signup - Sign-up form display
post /signup - Sign-up form submission

### Profile Page
Displays user's info and their favorite list

Path: /user-profile

Routes:
get /user-profile/:id - User's profile page
get /user-profile/favorite-list/:id - User's favorite list

### Logged-In Home Page
Displays the home page with user's name on top

Path: /musicHunt

Routes:
post /search/:<searched item> - Searches the album database
get /newForm - Reviews, comments for specific album
post /newForm - Posting and commenting on a review



