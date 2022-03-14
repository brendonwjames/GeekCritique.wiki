# Signing up
## Create User
* As a non authorized user I should be able to create an account so that I can have create my own posts, and engage with other posts.
### Acceptance Criteria
* When I navigate to the site, I am directed to a login page with a clear sign up button.
* When I click the sign up button, I am directed to a sign up form to create an account.
* When signing up I should be prompted to enter a username, email address, password, confirm password and a button to submit and redirect to a home page. 
* If I unsuccessfully try to sign up, the page should refresh with the info I have already input filled in.
* I want to feel like my account is safe. My account should not be able to be logged into with false information.

## Log in
* As a registered and authorized user, I want to be able to log into GeekCritique website, so I can post and review games.
### Acceptance Criteria
* When I'm on the log in page
    * I would like to be able to log in with an email and password.
    * I would like to be logged in once I submit the log in form.
* If email or password are invalid I will receive an invalid message and prompt with the login form again.

## Log out
* As a registered and authorized user, I want to be able to log out from the GeekCritique website, so I can ensure my accounts safety.
### Acceptance Criteria
* When I'm logged in a log out button will appear in the navigation.
* If I click the log out button I will be redirected to the home page and my session will end.


# Games
## Create Games Post
* As a registered user, I want to be able to create my own game post on the website, so I can share my interests with others.
### Acceptance Criteria 
* When I'm logged in there will be an "Add Game" button.
* When I click the button I am directed to a post form with name field, description field, img_src field, and a submit button.
* Once I click the submit button I will be directed to my home page.

## Read Games Post
* As a registered user, I want to be able to click on a games post, so I can view the selected post.
### Acceptance Criteria 
* When clicking on the image or text of the post I will get directed to the specific post details page.
* The page will show the img_src, name and description of the posts.
* The post page will have a review button.

## Update Games Post
* As a registered user, I want to be able to click the edit button, so I can change my selected post.
### Acceptance Criteria 
* In the post page there will be an edit button.
* Once I click the edit button I will be directed to the post form with the post already filled.
* I will be able to edit the input in the form.
* Once the changes are made there will be a confirm update button.
* When clicking the update button the changes will be saved and I'll be directed to my profile page with all my posts.

## Delete Games Post
* As a registered user, I want to be able to click a delete button, so I can delete any of my posts.
### Acceptance Criteria
* On the post page there will be a delete button if I own the post.
* When I click the delete button I will be directed to a confirmation page.
* In the confirmation page there will be a delete and cancel button.
* If I click the delete button the post will be deleted and I will be directed to my profile page with all my posts.
* If I click the cancel button I will be directed to the original page I was on.

# Reviews
## Read Reviews
* As a registered user, I want to be able to read reviews on posts, so I can see the opinions of other users.
### Acceptance Criteria
* When I'm on a post page, I will see an icon for reviews.
* When I click on the icon, a comments reviews bar will appear on the bottom of the post.
* The reviews bar will contain all of the previous reviews on the post.
* The reviews will be ordered.

## Create Review
* As a registered user, I want to be able to review posts, so I can share my opinions.
### Acceptance Criteria
* There will be a text input box on the post and selectable rating from 1-5.
* The rating will be required, the text input will not be required. I can write my own review, or leave it blank, in the text box and hit submit to add my review and rating.
* My new review will be added to the list of posted reviews for the post.

## Update Review (possibly optional, I may not want to allow review edits, only deletes)
* As a registered user, I want to be able to edit my reviews, so that I can fix mistakes and rephrase if necessary.
### Acceptance Criteria
* When I'm logged in, I will see a button for editing my own reviews.
* When I click the edit button, a new form will appear, pre-populated with the text from my original review.
* I can make changes, and click a submit button on the form to update my review.

## Delete Review
* As a registered user, I want to be able to delete my reviews, so that I can remove the review from the post.
### Acceptance Criteria
* When I'm logged in, I will see a button for editing reviews that I wrote on posts.
* When I click the delete button, a confirm delete button will popup to confirm my delete. 
* When I click the confirm delete button, my review will be removed from the reviews section.

# Shelves
## Create Shelf
* As a registered and authorized user, I want to be able to create shelves, so I can organize my created games into groups of my choosing.
### Acceptance Criteria
* When I'm on the main page, there will be a "my shelves" button on the navbar.
* When I click the "my shelves" button, I will be directed to a page that will have a create shelf button.
* When I click the create shelf button, I will have a popup form for creating a new shelf with a title.
* Game posts I have created will be able to be added to shelves I have created via a dropdown menu on the game post details page.

## Read Shelf
* As a registered and authorized user, I want to be able to see my shelves, so I can easily view my organized games.
### Acceptance Criteria
* When I'm on the "my shelves" page, there will be a list of all the shelves I've created.
* When I click on a specific shelf, I will be directed to a shelf details page that will display the games I have added to that shelf.

## Edit Shelf
* As a registered and authorized user, I want to be able to edit my created shelves, so I can re-organize my games.
### Acceptance Criteria
* When I'm on the "shelf details" page, there will be an edit shelf button that will allow me to edit my shelf.
* Games on my shelf will have a remove from shelf button below the image that will remove the game from the shelf.
* When I click submit, any changes I have made to the shelf will be confirmed.

## Delete Shelf
* As a registered and authorized user, I want to be able to remove any shelves I have created, so I can remove games from my shelves page.
### Acceptance Criteria
* When I'm looking at my shelves, there will be a "remove shelf" button at the bottom of the shelf container.
* When I click the button, a confirmation will popup to confirm the delete.
* When I click the confirm delete, the shelf and its games will be removed from my shelves.