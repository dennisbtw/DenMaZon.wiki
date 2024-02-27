# User Stories
## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my 
      password).
  * So that I can try again without needing to refill forms I entered valid data into.
### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /login page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my 
      password).
      * So that I can try again without needing to refill forms I entered valid data into.
### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the /signup or /login pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.
### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.
## Products

### Create Products:

* As a logged-in user, I want to create a product through a create product form.
* When I click on the "create product" button, I should be directed to the "/new-product" page.
* When I am on the "/new-product" page, I want to be able to fill out a form with product information and submit it by clicking a Create Product button.
* Error messages will appear below the input boxes if necessary data is omitted or invalid data is inputted, prompting users to address and fix the issues.

### View Products:

* All users should have access to view all products available on the "/all-products" page.
* Detailed product information and reviews should be accessible on the "/products/:productId" page.

### Edit Products:

* Logged-in users should have the ability to edit their products directly from the "/my-products" page.
* Upon clicking "Edit," users should be redirected to the "/products/:productId/edit" page, where form fields are pre-populated with existing information.
* If any inputs are invalid, users will receive error messages to guide them to correct any invalid inputs.

### Delete Products:

* Logged-in users should have the the ability to delete product listings directly from the "/my-products" page.
* Confirmation prompts will be provided to ensure the user's intent to delete the product.

## Reviews:

### Create Reviews:

* As a logged-in user, I want to post a review for a product on its page.
* The review form should include fields for title, description, and star rating.
* Clear error messages should guide me to fix any issues with my review inputs.

### View Reviews:

* Users should have the ability to view all reviews for a product on its page.
* Reviews should be displayed in descending order based on recency, allowing users to see the most recent reviews first.

### Edit Reviews:

* Logged-in users should have the ability to edit their reviews by clicking "Edit" next to the review title.
* Editing should occur in a modal window with pre-populated form fields.

### Delete Reviews:

* Logged-in users should be able to delete their reviews by clicking "Delete" next to the review title.
* Confirmation prompts should be displayed to ensure the user intends to delete the review.