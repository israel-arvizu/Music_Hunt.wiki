##  USER FACING ROUTES


### Log-In Page
Displays a log-in form.

****Path:**** ```/login```

****Routes:****

```get /login``` - Login form display

```post /login``` - Login form submission


***


### Sign-Up Page
Displays a sign up form.

****Path:**** ```/signup```

****Routes:****

```get /signup``` - Signup form display

```post /signup``` - Signup form submission


***


### Profile Page
Displays user's info and their favorite list.

****Path:**** ```/user-profile```

****Routes:****

```get /user-profile/:id``` - User's profile page

```get /user-profile/favorite-list/:id``` - User's favorite list


***


### Logged-In Home Page
Displays the home page with user's name on top and multiple album sections.


****Path:**** ```/musicHunt```

****Routes:****

```get /``` - Shows Top 10 Featured Albums & Editors Section

```post /search/:<searched item>``` - Searches the album database

```get /newForm``` - Reviews, comments for specific album

```post /newForm``` - Posting and commenting on a review








