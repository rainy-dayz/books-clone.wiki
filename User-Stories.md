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
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.

## Orders

### Create Order

* As a logged in _or_ logged out user, I want to be able to add books to my order.
  * When I'm on the `/books/:bookId` page:
    * I can add a book to my new order.

### Viewing Orders

* As a logged in _or_ logged out user, I want to be able to view a selection of all the books in my cart.
  * When I'm on the `/checkout` page:
    * I can view the books in my cart.
     

### Updating Orders

* As a logged in user  _or_ logged out user, I want to be able to edit the quantity of a book with a + or - button
  * When I'm on the `/checkout` page:
    * I can click "+" or "-" to make permanent changes to Orders.
      * So that I can add a book to my cart.

### Deleting Orders

* As a logged in user  _or_ logged out user , I want to be able to delete my books from my order by clicking a Delete button associated with the order in my cart.
  * When I'm on the `/checkout` page:
    * I can click "Delete" to permanently delete a book from my cart.

## Reviews

### Create Review

* As a logged in user, I want to be able to add a review for a book i bought.
  * When I'm on the `/books/:bookId` page:
    * I can add a review for a book .

### Viewing Reviews

* As a logged in _or_ logged out user, I want to be able to view a selection of all the reviews for a book.
  * When I'm on the `/books/:bookId` page:
    * I can view the reviews for a book.
     

### Updating Reviews

* As a logged in user , I want to be able to edit the reviews i made for a book
  * When I'm on the `/books/:bookId` page:
    * I can click "Edit" button to make permanent changes to my Review.


### Deleting Reviews

* As a logged in user , I want to be able to delete my reviews for a book .
  * When I'm on the `/books/:bookId` page:
    * I can click "Delete" to permanently delete a review for a book.