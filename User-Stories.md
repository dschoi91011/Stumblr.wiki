# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the login form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like a button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via a log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the home page.
      * So that I can easily log out to keep my information secure.

## Posts

### View posts

* As a logged-in user, be able to see all posts.
  * Route: `/`
    * Show all posts.

* As a logged-in user, be able to see the details of a posts.
  * Route: `/:post_id`
    * Show a post, including details and comments.

* As a logged-in user, be able to see all posts created by current user.
  * Route: `/current`
    * Show all posts made by current user.

### Create post

* As a logged-in user, be able to create my own post.
  * Route: `/`
    * Create/submit new post. Upon submission, redirect to newly created post details page at <route>.

### Update post

* As a logged-in user, be able to edit/update current user's posts.
  * Route: `/:post_id`
    * Update details of a post created by current user. Upon submission, redirect to updated post's details page at <route>.

### Delete post

* As a logged-in user, be able to delete current user's posts.
  * Route: `/:post_id`
    * Delete a post created by current user. Upon deletion, redirect to page listing of all posts made by current user at <route>.

## Comments

### View comments

* As a logged-in user, be able to see all comments on a post.
  * Route: `/:post_id/comments`
    * Show all comments of a post.

### Create comment

* As a logged-in user, be able to create/submit a comment on a post.
  * Route: `/:post_id/comments`
    * Create and leave a comment on a post not made by current user.

### Update comment

* As a logged-in user, be able to edit/update comments.
  * Route: `/:post_id/comments`
    * Update a comment posted by current user.

### Delete comment

* As a logged-in user, be able to delete comment.
  * Route: `/:post_id/comments`
    * Delete a comment made by current user.

## Images

### View images
* A logged-in user can view images of any post, if there is an image.
  * Route: `/:post_id`
    * View image as user.

### Create images 
* Logged-in users can create images for their posts.
  * Route: `/:post_id`
    * Add image to current user's post.

### Delete images
* Logged-in users can delete images from their own posts.
  * Route: `/:post_id/:image_id`
    Remove image from current user's post.

## Likes

### View likes

* As a logged-in user, be able to see who liked a post.
  * Route: `/:post_id/likes`
    * Show all users who liked a post.

### Create like

* As a logged-in user, be able to like a post.
  * Route: `/:post_id/likes`
    * Add a like to a post.

### Delete like

* As a logged-in user, be able to remove own like from a post.
  * Route: `/:post_id/likes`
    * Delete a like from a post.

## Follows

### View follows

* As a logged-in user, be able to see who I'm following.
  * Route: `/following`
    * Show all users I'm following.

### Create follow

* As a logged-in user, be able to follow another user.
  * Route: `/:user_id`
    * Follow another user.

### Delete follow

* As a logged-in user, be able to unfollow another user that I am currently following.
  * Route: `/:user_id`
    * Unfollow another user.