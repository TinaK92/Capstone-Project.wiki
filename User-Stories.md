# Homepage
When a user comes to my website, they can view Login buttons, Sign Up buttons, and they can also view all the movies that have been added to the site by other users.
## When I am on the homepage '/':
- I would like users to see the button to login
- I would like users to see the button to Sign Up
- Users can also look at movies but they wont be able to create a new movie, rate, or comment until they are logged in. 
# Users
## Sign Up
As an unregistered and unauthorized user, I want to be able to sign up for the website via a button 'Sign-Up" that navigates you to the sign-up form.
### When I'm on the '/signup' page:
- I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
- I would like the website to log me in upon successful completion of the sign-up form.
  - So that I can seamlessly access the site's functionality.
### When I enter invalid data on the sign-up form:
- I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
- So that I can try again without needing to refill forms I entered valid data into.

## Log In
As a registered and unauthorized user, I want to be able to log in to the website via a 'Login" button that navigates you to the log-in form.
### When I'm on the '/login' page:
- I would like to be able to enter my email and password on a clearly laid out form.
- I would like the website to log me in upon successful completion of the lob-up form.
  - So that I can seamlessly access the site's functionality.
### When I enter invalid data on the log-up form:
- I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
  - So that I can try again without needing to refill forms I entered valid data into.

## Demo User
As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
### When I'm on either the '/signup' or '/login' pages:
- I can click on a Demo User button to log me in and allow me access as a normal user.
  - So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out 
As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
### While on any page of the site:
- I can log out of my account and be redirected to the home page displaying all movies/shows.
  - So that I can easily log out to keep my information secure.

# Movies & Shows 
## Adding Movies/Shows
As a logged in user, I want to be able to post new movies/shows.
### When I'm on the '/new-movie' page:
- I can write and submit a new movie or show.

## View Movies/Shows
As a logged in or logged out user, I want to be able to view all movies and tv shows.
### When I am on the '/' page:
- I can view all movies and tv shows that have been posted to the site.
- Users can use categories to narrow down their search for movies that want to watch.

## Updating Movies/Shows
As a logged in user, I want to be able to edit my posted movies and/or show by clicking an Edit button associated with Movie or Show.
### When I'm on the /movieshow/:id page: 
- I can click "Edit" to make permanent changes to the movie or show I have posted.
  - So that i can fix any errors I may have made

## Deleting Movies/Shows
As a logged in user, I want to be able to delete my movie or show by clicking a Delete button associated with the movie or show.
### When I'm on the /movieshow/:id page:
- I can click Delete to permanently delete a movie or show that I have posted.

# Comments
## Create a Comment
As a logged in user, I want to be able to post a new comment.
### When I'm on the /new-comment page:
- I can write and submit a new comment.
  - So that I can share my thoughts about the specific movie or show I am commenting on.

## View Comments 
As a logged in or logged out user, I want to be able to view all comments under a specific movie or show.
### When I'm on the /movieshow/:id page:
- I can view the comments left under a specific movie or show.
  - So I can see other users thoughts on that movie or show.

## Updating Comments
As a logged in user, I want to be able to edit my comments by clicking an Edit button associated with my comment.
### When I'm on the /movieshow/:id page:
- I can click Edit to make permanent changes to the comment i have posted.
  - So that I can fix any errors I may have made when posting my comment.

## Deleting Comments 
As a logged in user, I want to be able to delete my comment by clicking a Delete button associated with comment.
### When I'm on the /movieshow/:id page:
- I can click Delete to make permanent delete the comment I have posted.






