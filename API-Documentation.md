# API-ROUTES 
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

# Favorite Lists 
* A logged-in user may alter their favorite list by removing or adding "favorited" albums from the list without causing a refresh or redirect.
 * ``` DELETE /api/favorite-lists/:id ```
* ``` POST /api/favorite-lists/:id ``` 
* ``` PUT /api/favorite-lists/:id ``` 

# Reviews
* A logged-in user should be able to post a review and see it added in real time without the need for refreshing.
 * ``` DELETE /api/review/:id ```
* ``` POST /api/review/:id ``` 
* ``` PUT /api/review/:id ```

# Comments
* A logged-in user should be able to post a comment under a review and see it added in real time without the need for refreshing.
 * ``` DELETE /api/review/:id/
* ``` POST /api/review/:id ``` 
* ``` PUT /api/review/:id ```