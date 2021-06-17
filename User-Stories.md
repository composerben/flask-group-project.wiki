# Users 

## View SITE
* As a recurring user OR a guest I want to be navigate through the site and see all the posts which would render on the main page.
  * As a recurring user OR a guest I want to be see all comments for all posts that have been written in DATE order.
     * I want to be able to navigate through the posts and comments.

### Register
* As a new and incoming user, I want to be able to register for the website using a form.
  * When I'm on the `'/register'` page:
    * I would like to be able to enter my username, email, password, location, and confirm password in a clear and easy-to-follow form.
    * Upon creating my new profile I would like to be logged in && like to able to see the `/main-page` with my username up top as a confirmation.
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).

### Logging in
* As a recurring user, I want to be able to login for the website using a login form.
  * When I'm on the `/main-page` page:
    * I would like to be able to enter my email && password in a clear and easy to follow form (with a login button) on the top right.
    * Upon logging in I would like to be able to see the `/main-page` with my username up top as a confirmation.
  * When I enter invalid data on the login form:
    * I would like to see 'INCORRECT PASSWORD' if password doesn't match the email.
    * I would like to see 'INCORRECT EMAIL' if email doesn't exist.

 
### Logging out
* As a recurring user, I want to be able to log out from the website using logout button.
  * When logout button is clicked:
    * I would like to be able to be redirected to `/log-in`.
    
### Guest User
* As a GUEST user, I want to be able to view the website but NOT edit anything.
  * I will know that I am a Guest User because it will say WELCOME GUEST USER && the login as well as the signup options will be visible.
  * I will have a default location set up so that I may experience the site but only with viewing abilities.

# Posts (FUNCTIONALITY OF PAGE)

### 

# Comments

### Create Comment
* As a logged in user I want to be able to write a comment for a post.
  * When I'm on `/main-page` page 
    * I can click on a COMMENT button on a Post it drops down a textarea
    * I can also click on a POST button which when I click adds the comment to the current post.
       

### Delete Review
### Create Comment
* As a logged in user I want to be able to delete a comment for a post.
  * When I'm on `/main-page` page 
    * I can click on a DELETE button on a Post if it is mine and delete it. 

### Edit Comment
* As a logged in user I want to be able to edit a comment for a post.
  * When I'm on `/main-page` page 
    * I can click on a EDIT button on a Post if it is mine and edit it.
       * If I click SUBMIT COMMENT button it updated the page with the comment.
       * If I click CANCEL button it restores the comment unedited.


# Collections

### Create Collection
* As a recurring user I want to be able to create a collection of movies.
  * When I'm on my `/${profile}` page on 
    * I can click on a CREATE-COLLECTION button it that takes me to `/collection` page where I can create a collection using a form.
       * If I click SUBMIT COLLECTION button it takes me to '/${profile}' to view my collections.
       * If I click CANCEL button it takes me to '/${profile}' without saving changes.

### Delete Collection
* As a recurring user I want to be able to delete collection that I have created.
  * When I'm on `/${profile}` page 
    * I can click on a EDIT/DELETE button it that takes me to `/collection` page where I can EDIT my previous collection or DELETE it.
       * If I click SUBMIT COLLECTION button it takes me to '/${profile}' to view changes
       * If I click CANCEL button it takes me to '/${profile}' without saving changes.

### Edit Collection
* As a recurring user I want to be able to edit a collection that I have created.
  * When I'm on `/${profile}` page 
    * I can click on a EDIT/DELETE button it that takes me to `/collection` page where I can EDIT my previous review or DELETE it.
       * If I click SUBMIT COLLECTION button it takes me to my '/${profile}' to view changes.
       * If I click CANCEL button it takes me to '/${profile}' without saving changes.


#Like/Dislike
* If I click LIKE POST button it adds a "like" to the post.
       * If I click DISLIKE POST button it it adds a "dislike" to the post.

