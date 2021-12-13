# Users

### Sign Up Functionality
User Story
as a user, I want to create an account (`/signup`) so I can use logged in user features.

Acceptance Criteria
- [ ] A link/button appears in the navigation for Sign Up (only when not already logged in).
- [ ] When clicking the link/button the user is redirected to a sign-up form (`/signup`).
- [ ] After filling out the form and clicking a Submit button an account is created.
- [ ] The user is redirected to the homepage.
- [ ] The user can visually identify they’ve been logged in/signed up by having their username displayed in the navbar.


### Login Functionality
User Story
As a user with an account I want to login (`/login`) to my account so I can use logged in user features.

Acceptance Criteria
- [ ] A link/button appears in the navigation for login (only when not already logged in).
- [ ] When clicking the link/button the user is redirected to a login form (`/login`). 
- [ ] After filling out the form with email and password and clicking a Login button the user is logged in.  
- [ ] The user is redirected to the homepage
- [ ] The user can visually identify they’ve been logged in by having their username displayed in the navigation bar. 

### Logout Functionality
User Story
As a user with an account I want to logout (`/logout`)of my account to ensure it is not used without my permission.

Acceptance Criteria

- [ ] A link/button appears in the navigation for Log Out (only when logged in).
- [ ] When clicking this button/link the session ends and the user is logged out. 
- [ ] When refreshing the page or traveling to other pages the user does not appear to be logged in.
- [ ] The logged-out user can log in with a separate account without issue. 
- [ ] The logged-out user gets redirected to the homepage.

# Listings

### Create Listing
User Story
As a signed in user I want to create and own a listing so that I can advertise my game (`/listings`).

Acceptance Criteria
- [ ] A link/button appears in the sidebar to create a listing.
- [ ] this link button, when pressed, will redirect to a new page with the form to make a new listing (`/listings`).
- [ ] at the bottom of the form is a submit link (`/listings`) to create your listing.

### Edit Listing
User Story
As a signed in user I want to edit a listing that I own so that I can update its information (`/listings`).

Acceptance Criteria
- [ ] A link/button appears on the listing page to edit the listing
- [ ] this link button, when pressed, will redirect to a new page with the form to edit your listing (`/listings`).
- [ ] at the bottom of the form is a submit link (`/listings`) to edit your server.

### Delete Listing
User Story
As a signed in user I want to delete a listing that I own so that I can post new projects (`/listings`).

Acceptance Criteria
- [ ] A link/button appears on the listing page to delete the listing
- [ ] this link button, when pressed, prompt the user for confirmation.  If user confirms it deletes the listing

# Carts

### Add Game
User Story
As a signed in user I want to be able to add games to my cart (`/cart`).

Acceptance Criteria
- [ ] A link/button appears on a listing that I do not own to add to cart.
- [ ] this link button, when pressed, will add this listing to the cart (`/cart`).

### Remove Game
User Story
As a signed in user I want to remove a game from my cart (`/cart`).

Acceptance Criteria
- [ ] A link/button appears in the cart sidebar to remove a game
- [ ] this button, when pressed, will remove the current game from my cart (`/listings`).

# Reviews

### Add Review
User Story
As a signed in user I want to be able to add my review to a game listing  (`/listings/:listingId/reviews`).

Acceptance Criteria
- [ ] A link/button appears on a listing that I do not own to add my review.
- [ ] this button, when pressed, will show a modal with a form for me to fill out for my reivew. 
- [ ] at the bottom of the form is a submit link (`/listings/:listingId/reviews`) to create my review.

### Edit Review
User Story
As a signed in user I want to edit my review (`/cart`).

Acceptance Criteria
- [ ] A link/button appears in the review to edit it.
- [ ] this button, when pressed, allow me to edit my review inline.
- [ ] at the bottom of the form is a submit link (`/listings/:listingId/reviews`) to edit my review.

### Delete Review
User Story
As a signed in user I want to delete my review (`/cart`).

Acceptance Criteria
- [ ] A link/button appears in the review to delete it.
- [ ] this button, when pressed, prompts me for confirmation. If user confirms it deletes the listing

# Search
User Story
As a any user I can search posted game listings (`/`).

Acceptance Criteria
- [ ] A search bar appears on the homepage
- [ ] this search bar, on change will filter the shown listings


# Favorites

### Add Game
User Story
As a signed in user I want to be able to add games to my favorites (`/favorites`).

Acceptance Criteria
- [ ] A link/button appears on a listing to add it to my favorites.
- [ ] this button, when pressed, will add this listing to my favorites (`/favorites/add`).

### Remove Game
User Story
As a signed in user I want to remove a game from my cart (`/favorites`).

Acceptance Criteria
- [ ] A link/button appears on a listing to remove it to my favorites.
- [ ] this button, when pressed, will remove this listing from my favorites (`/favorites/remove`).

# Tags

### Add Tag
User Story
As a signed in user I want to be able to add a tag to a game listing I own (`/listings/:listingId/tags`).

Acceptance Criteria
- [ ] A link/button appears on a listing to add a tag to it.
- [ ] this button, when pressed, will have me select a tag from a drop down menu to add to the listing.

### Remove Tag
User Story
As a signed in user I want to be able to remove a tag from a game listing I own (`/listings/:listingId/tags`).

Acceptance Criteria
- [ ] when hovering a tag a button appears, when pressed, will remove this tag from my listing (`/listings/:listingId/tags`).

# Profiles

### Edit Profile
User Story
As a signed in user I want to be able to edit my profile (`/users/:userId`).

Acceptance Criteria
- [ ] when on my profile a button will appear to edit my profile.
- [ ] this button, when pressed, will let me edit my profile (`/users/:userId`).

### Delete User
User Story
As a signed in user I want to be able to delete my account (`/users/:userId`).

Acceptance Criteria
- [ ] when on my profile a button will appear to delete my account.
- [ ] this button, when pressed, prompts me for confirmation. If I confirm it deletes my account.