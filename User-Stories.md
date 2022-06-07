# User Stories

# Users/Accounts
### Sign up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    * When I'm on the ``users/sign-up`` page:
        * I would like to be able to enter my username, email, biography and preferred password on a clearly laid out 
        form.
        * I would like the website to log me in upon successful completion of the sign-up form.
            * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the sign-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my 
         valid entries (except my password).
        * So that I can try again without needing to refill forms I entered valid data into.
<details>
    <summary>Acceptance Criteria</summary>

- [ ] Display a ‘sign up’ button on the navigation bar
- [ ] User clicks the ‘sign up’ button and it takes them to a sign up form
- [ ] User fills in all required fields
- [ ] ’Submit’ button at the bottom of form is displayed
- [ ] When user correctly enters all fields, when clicked, it will welcome the user and redirect them to the users profile
- [ ] If user enters fields incorrectly, when the submit button is clicked, it will inform the user of incorrect fields and ask them to correct their mistakes, while keeping the information that was correct so they don’t have to type it in again

</details>

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    * When I'm on the ``users/log-in`` page:
        * I would like to be able to enter my username/email and password on a clearly laid out form.
        * I would like the website to log me in upon successful completion of the form.
            * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the log-up form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my 
        valid entries (except my password).
            * So that I can try again without needing to refill forms I entered valid data into.
<details>
    <summary>Acceptance Criteria</summary>

- [ ] Display a ‘log in’ button on the navigation bar
- [ ] User clicks the ‘log in’ button and it takes them to a log in page
- [ ] a link to ‘sign up’ form is below log-in fields in case user doesn’t have an account
- [ ] User fills in all required fields to log in
- [ ] ’Submit’ button at the bottom of form is displayed
- [ ] When user correctly enters all fields, when clicked, it will redirect them to the home page
- [ ] If user enters fields incorrectly, when the submit button is clicked, it will inform the user of incorrect fields and ask them to correct their mistakes, while keeping the information that was correct so they don’t have to type it in again

</details>

### Demo user
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the ``users/sign-up`` and ``users/log-in`` pages to allow me to visit the site as a guest without signing up or logging in.
    * When I'm on either the ``users/sign-up`` or ``users/log-in`` pages:
        * I can click on a Demo User button to log me in and allow me to view pages but I won't be able to submit any 
        posts
            * So that I can view the site's features and functionality without needing to stop and enter credentials.
<details>
    <summary>Acceptance Criteria</summary>

- [ ] A demo user is created in the database
- [ ] The demo user has all of the necessary privileges needed to properly interact with the site

- [ ] Display a ‘sign up’ button on the navigation bar
- [ ] User can click the ‘sign up’ button and it takes them to a sign up page
- [ ] Display a 'log in as demo user' link on the sign up form
- [ ] Upon clicking that link, the user is signed in as the demo user and redirected to the home page

- [ ] Display a ‘log in’ button on the navigation bar
- [ ] User can click the ‘log in’ button and it takes them to a log in page
- [ ] Display a 'log in as demo user' link on the log in form
- [ ] Upon clicking that link, the user is signed in as the demo user and redirected to the home page

</details>

### Log out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    * While on any page of the site:
        * I can log out of my account and be redirected to the home page.
            * So that I can easily log out to keep my information secure.
<details>
    <summary>Acceptance Criteria</summary>

- [ ] Display a log out button on the navigation bar
- [ ] User clicks "log out" and will be redirected to the home page
- [ ] All of the necessary privileges a logged in user has are properly revoked

</details>

### Edit Profile
* As a logged in and authorized user, I want to edit my profile via an easy to find edit button under /my-profile page
* When I click edit, I'm presented with an edit profile form
    * There I can change email, password, biography, username
        * So that I can easily update my profile anytime

<details>
    <summary>Acceptance Criteria</summary>
- [ ] 'Edit' button will be listed on profile page
- [ ] Clicking the 'Edit' button will not redirect user, but instead prompt an edit form 
- [ ] 'Submit' button at bottom of form is displayed
- [ ] 'Cancel' button at bottom of form is displayed to cancel any changes
- [ ] When a user correctly enters all fields, a User can click on the 'Submit' button to submit changes, page loads to show updates
- [ ] If a user incorrectly enters information, the page should populate an error message listing all errors, while keeping correct info

</details>

# Climb Lists
### Add to Climb List
* As a logged in user, I can add a route to either a "want to climb" list or a "have climbed" list
    * when I'm on a ``routes/:routeId`` page:
	* there should be a drop down menu that allows me to change climb status 
        * the dropdown menu will include only two options: 
            * Add to my have climbed
            * Add to my want to climb
            * changing the status will add the route to one of my lists
<details>
    <summary>Acceptance Criteria</summary>

- [ ] Display a drop down menu on the route page
- [ ] Dropdown will have default display "Add to climb list"
- [ ] User can select between "want to climb" and "have climbed"
- [ ] Choosing either option will add that route to the user's chosen climb list
- [ ] The status of the dropdown menu will remain the same upon refresh/logging back in 

</details>

### View Climb List
* As a logged in user, I want to be able to view my two climb lists
    * when I’m on my profile, I can click on a link that will redirect me to ``/my-climb-list`` page:
        * I can see two of my climb lists with all the routes in both lists
    * when I am on a /routes/:routeId page:
	* I can see my climb status: Add to climb list, Want to climb, Have Climbed
	    * the dropdown should show “Add to climb list” if I have not added to either list
<details>
    <summary>Acceptance Criteria</summary>

- [ ] Display links to climb lists on logged in user's profile page
- [ ] User clicks on link and will be redirected to climb lists page
- [ ] A logged in user can see the climb lists links on other users profile pages

</details>

### Update List
* As a logged in user I want to be able to update my climb lists or climb status
    * When I am on a ``routes/routeId`` page:
	* I should be able to change/update the climb status by choosing the other option in the dropdown list
        * I should not be able to delete from my lists on this page or from the dropdown menu
<details>
    <summary>Acceptance Criteria</summary>

- [ ] A logged in user can see climb status for each route on that individual route page
- [ ] User can change climb status by choosing the other option in the dropdown menu
- [ ] Once user updates their status, the route will be removed from the previous list and added to the new list

</details>

### Delete from List
* As a logged in user I want to be able to delete from my climb lists
    * When I am on ``/my-climb-list`` page:
	* I should be able to delete individual routes in either climb list
	* I should be able to completely reset/clear either or both climb lists

<details>
    <summary>Acceptance Criteria</summary>

- [ ] A logged in user can click on the climb lists links on their profile page
- [ ] User will be redirected to their climb lists page which will display all the routes user has added to both lists
- [ ] There will be a button or option for the user to delete individual routes in their lists
- [ ] When the user clicks on the delete individual route button, there will be a pop up to confirm deletion
- [ ] If the user clicks "confirm", the route will be removed from the list
- [ ] The user's climb status of the deleted route will be reset on that route's individual page as well
- [ ] If the user clicks on "I don't want to delete" the pop up will close and nothing will happen
- [ ] There will be a button or option for the user to completely clear either or both lists
- [ ] Upon clicking 'Clear all' the same pop up will ask the user to confirm deletion
- [ ] The user will not be able to see these delete buttons when viewing other users climb lists

</details>

# Routes
### Add a route post
* As a registered and authorized user, I want to be able to create a new route post via a post form.
    * When I'm on the /routes/new page:
        * I would like to be able to enter a title, description, optional image link, difficulty, type, and protection option.
        * I would like the website to redirect me to my new post upon successful completion of the new-post form.
    * When I enter invalid data on the new-post form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries.
        * So that I can try again without needing to refill forms I entered valid data into.
<details>
    <summary>Acceptance Criteria</summary>

- [ ] Display ‘Routes’ tab in the navigation bar
- [ ] User can click on the ‘Routes’ tab
- [ ] Once clicked it will direct them to a page with a list of all routes
- [ ] ‘Add Route’ button will be displayed at the top of the list of all crags
- [ ] When clicked it will direct the user to a form to fill out
- [ ] ’Submit’ button at the bottom of form is displayed
- [ ] When user correctly enters all fields and submits, the form will create the route in the database and direct user to that route’s page
- [ ] If user enters fields incorrectly, when the submit button is clicked, it will inform the user of incorrect fields and ask them to correct their mistakes, while keeping the information that was correct so they don’t have to type it in again

</details>

### View individual route
* As a unregistered or registered user, I want to be able to view an individual route post.
    * When I'm on the /routes/:routeId page:
        * I would like to be able to clearly view the posts title, description, image, difficulty, type, and protection information.
        * I would like to view other users comments in a clearly ordered list.
        * I would like to view the routes rating.

<details>
    <summary>Acceptance Criteria</summary>

- [ ] Display ‘Routes’ tab in the navigation bar
- [ ] User can click on the ‘Routes’ tab
- [ ] Once clicked it will direct them to a page with a list of all routes
- [ ] User can click on each individual route
- [ ] Once clicked it will direct them to a page with the specific route they chose via :routeId

- [ ] User can also search for a specific route
- [ ] All pages will display a search in the navigation bar
- [ ] User will type in the route they are looking for
- [ ] When they press enter it will take them to a page displaying routes that match the search via regex
- [ ] If no route posts match the search, "No routes found with the name 'searched name' have been found" will be displayed.

</details>

### View all routes
* As a unregistered or registered user, I want to be able to view a page with all route posts.
    * When I'm on the /routes page:
        * I would like to be able to clearly view all route posts titles and images.
        * I would like the ability to click on any route post and be redirected to its own individual page.
        * So I can explore any route that peaks my interest.

<details>
    <summary>Acceptance Criteria</summary>

- [ ] Display ‘Routes’ tab in the navigation bar
- [ ] User can click on the ‘Routes’ tab
- [ ] Once clicked it will direct them to a page with a list of all routes

</details>

### View all routes I as a user created
* As a registered user, I want to be able to view a page with all of my created route posts.
    * When I'm on the /my-routes page:
        * I would like to be able to clearly view all route posts that I have created with their respective titles.
        * I would like the option to edit or delete each of my route posts.
        * I would like to be redirected to the individual route post upon clicking the respective list item.

<details>
    <summary>Acceptance Criteria</summary>

- [ ] Display a profile button in the navigation bar
- [ ] User can click on the profile button to get to their profile
- [ ] Display a ‘my routes’ tab on the user profile
- [ ] User can click on ‘my routes’ tab
- [ ] When clicked it will expand and show a list of routes they have created

</details>

### Edit my route posts
* As a registered user, I want to be able to edit an individual route post that I have created via an edit form.
    * When I'm on the /routes/:routeId page:
        * I would like a clearly laid out form of every element in the post.
        * I would like a cancel button that hides the edit form.
        * I would like a clear submit button with a confirmation pop-up.
        * So I can confirm my new route details.

<details>
    <summary>Acceptance Criteria</summary>

- [ ] Display a profile button in the navigation bar
- [ ] User can click on the profile button to get to their profile
- [ ] Display a ‘my routes’ tab on the user profile
- [ ] User can click on ‘my routes’ tab
- [ ] When clicked it will expand and show the routes they have created
- [ ] User can click on a specific route
- [ ] When clicked it will redirect them to the route
- [ ] User’s route will display an ‘Edit’ button
- [ ] Once clicked it will display a form to update the route
- [ ] ’Submit’ button at the bottom of form is displayed
- [ ] When user correctly enters all fields when clicked it will update the crag and direct user to that crag’s page
- [ ] If user enters fields incorrectly, when the submit button is clicked, it will inform the user of incorrect fields and ask them to correct their mistakes, while keeping the information that was correct so they don’t have to type it in again

- [ ] User can also type in the search in the navigation bar for the specific crag they want to edit
- [ ] When on the crags page, as long as it’s the users crag an ‘Edit’ button will be displayed
- [ ] Once clicked it will display a form to update the crag
- [ ] ’Submit’ button at the bottom of form is displayed
- [ ] When user correctly enters all fields and submits, the form will update the route in the database and direct user to that route’s page
- [ ] If user enters fields incorrectly, when the submit button is clicked, it will inform the user of incorrect fields and ask them to correct their mistakes, while keeping the information that was correct so they don’t have to type it in again

</details>

# Crags
### Add a crag post
  * As a registered and authorized user, I want to be able to easily post a new crag to the website.
    * When I am on the home page, I would like to be able to locate the ‘crags’ option on the navigation bar at the top, and click on it to view all of the crags.
        * Once redirected to the /crags page I would like to easily find a button that allows me to add a crag to the list of crags.
            * Clicking the add crag button will populate a form that has the fields to fill in to create a new crag. I will fill in the name, location and description of the crag, with an optional image to add. 
            * When I have all of the fields filled out I want an easy to find submit button to add my crag to the page.
            * When I have successfully created a crag I would like to be redirected to that specific crag page.
                    * So that I can add a crag to the website with ease.
    * When I enter invalid data on the crag form:
        * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries.
            * So that I can try again without needing to refill forms I entered valid data into.
<details>
    <summary>Acceptance Criteria</summary>

- [ ] Display ‘Crags’ tab in the navigation bar
- [ ] User can click on the ‘Crags’ tab
- [ ] Once clicked it will direct them to a page with a list of all crags
- [ ] ‘Add Crag’ button will be displayed at the top of the list of all crags
- [ ] When clicked it will direct the user to a form to fill out
- [ ] ’Submit’ button at the bottom of form is displayed
- [ ] When user correctly enters all fields when clicked it will create the crag and direct user to that crag’s page
- [ ] If user enters fields incorrectly, when the submit button is clicked, it will inform the user of incorrect fields and ask them to correct their mistakes, while keeping the information that was correct so they don’t have to type it in again

- [ ] Display a profile icon in the navigation bar
- [ ] User clicks on the profile icon to get to their profile
- [ ] Display a ‘my crags’ tab on the user profile
- [ ] User can click on ‘my crags’ tab
- [ ] When clicked it will expand and show the crags they have created
- [ ] ‘Add Crag’ button is displayed at the top
- [ ] When clicked it will redirect them to a form to fill out
- [ ] ’Submit’ button at the bottom of form is displayed
- [ ] When user correctly enters all fields when clicked it will create the crag and direct user to that crag’s page
- [ ] If user enters fields incorrectly, when the submit button is clicked, it will inform the user of incorrect fields and ask them to correct their mistakes, while keeping the information that was correct so they don’t have to type it in again

</details>

### View all crags
  * As an unregistered or registered user, I want to be able to view all of the crags on the website.
    * When I am on the home page, I would like to be able to locate the ‘crags’ option on the navigation bar at the top, and click on it to view all of the crags.
        * So that I can easily navigate to the crags.
<details>
    <summary>Acceptance Criteria</summary>

- [ ] Display ‘Crags’ tab in the navigation bar
- [ ] User can click on the ‘Crags’ tab
- [ ] Once clicked it will direct them to a page with a list of all crags

</details>

### View individual crag
  * As an unregistered or registered user, I want to be able to easily view an individual crag on the website
    * When I am on the /crags page, I would like to easily click on a crag link that will redirect me to that individual crag
        * So that I can easily view a specific crag
    * If I know what specific crag I would like to look up I would also like the option to type the name of the crag into the search bar located in the navigation bar at the top of the page
        * When I press enter it will redirect me to that crag's page
            * So the I can easily look up a specific crag
<details>
    <summary>Acceptance Criteria</summary>

- [ ] Display ‘Crags’ tab in the navigation bar
- [ ] User can click on the ‘Crags’ tab
- [ ] Once clicked it will direct them to a page with a list of all crags
- [ ] When on the crag page there will be a list of crags
- [ ] User can click on each individual crag
- [ ] Once clicked it will direct them to the specific crag they chose

- [ ] User can also search a specific crag
- [ ] All pages will display a search in the navigation bar
- [ ] User will type in the crag they are looking for
- [ ] When they press enter it will take them to the specific crag they typed in
- [ ] If it does not exist then a 404 crag not found page will show

</details>

### View all crags I created
  * As a registered and authorized user, I want to view all of the crags that I have created.
    * From the home page I would like to easily find the profile button on the navigation bar to redirect myself to my profile page.
        * When on the /my-profile page, I would like to easily find a tab that says ‘my crags’, and when clicked will take me to all the crags that I have created.
            * So that I can view all of the crags I have created with ease.
<details>
    <summary>Acceptance Criteria</summary>

- [ ] Display a profile icon in the navigation bar
- [ ] User clicks on the profile icon to get to their profile
- [ ] Display a ‘my crags’ tab on the user profile
- [ ] User can click on ‘my crags’ tab
- [ ] When clicked it will expand and show the crags they have created

</details>

### Edit my crag posts
  * As a registered and authorized user, I want to be able to go into the crags that I have created and be able to edit them. I will only have access to edit the crags I have created.
    * From the /home page I would like to easily find the profile button on the navigation bar to redirect myself to my profile page.
        * When on the /my-profile page, I would like to easily find a tab that when clicked will take me to all the crags that I have created.
            * From there I would like to edit a specific crag with an easy to find edit button.
                * When I click the edit button a form will populate to edit the crag.
                    *  I will edit the name, location and description of the crag, with an optional image to edit. 
                    * When I have all of the fields filled out that I want to change, I will click an easy to find submit button .
                    * When I have successfully edited a crag, I would like to see those changes on /my-crags page
                            * So that I can edit a crag with ease.
        * When I enter invalid data on the crag form:
            * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries.
                * So that I can try again without needing to refill forms I entered valid data into.
<details>
    <summary>Acceptance Criteria</summary>

- [ ] Display a profile icon in the navigation bar
- [ ] User clicks on the profile icon to get to their profile
- [ ] Display a ‘my crags’ tab on the user profile
- [ ] User can click on ‘my crags’ tab
- [ ] When clicked it will expand and show the crags they have created
- [ ] User can click on a specific crag
- [ ] When clicked it will redirect them to the crag
- [ ] User’s crags will display an ‘Edit’ button
- [ ] Once clicked it will display a form to update the crag
- [ ] ’Submit’ button at the bottom of form is displayed
- [ ] When user correctly enters all fields when clicked it will update the crag and direct user to that crag’s page
- [ ] If user enters fields incorrectly, when the submit button is clicked, it will inform the user of incorrect fields and ask them to correct their mistakes, while keeping the information that was correct so they don’t have to type it in again

- [ ] User can also type in the search in the navigation bar for the specific crag they want to edit
- [ ] When on the crags page, as long as it’s the users crag an ‘Edit’ button will be displayed
- [ ] Once clicked it will display a form to update the crag
- [ ] ’Submit’ button at the bottom of form is displayed
- [ ] When user correctly enters all fields when clicked it will update the crag and direct user to that crag’s page
- [ ] If user enters fields incorrectly, when the submit button is clicked, it will inform the user of incorrect fields and ask them to correct their mistakes, while keeping the information that was correct so they don’t have to type it in again

</details>

# Reviews
### Add review on a route
  * As a logged in/authorized user, when I am on the homepage ("/"), 
    * I can click on a button that represents a route ("/routes/:routeId"), 
        * and click on a button (that says Review) that allows me to POST a review.

* When I click on Review, I will be redirected to a form ("/:routeId/review") 
    * that allows me to fill out text areas/text labeled 
        * Title, Body, userId, and rating of the route.
    * Then, once all of the required fields are completed, I can click on submit 
        * to post my review about the route, and then be redirected to the route page
            * with my review visible. ("/routes/:routeId").

<details>
    <summary>Acceptance Criteria</summary>

- [ ] Display 'Routes' tab in the navigation bar
- [ ] User can click on 'Routes' tab
- [ ] Clicking on 'Routes' tab will redirect user to a page of all listed routes (by State?)
- [ ] User can click on an existing route
- [ ] User will be redirected to the specific route page that was clicked
- [ ] 'Post Review' button will be displayed at the top of the page
- [ ] When clicked, will redirect to a form page to fill out
- [ ] 'Submit' button will be below all textarea input fields
- [ ] When there is an value for all input fields, clicking 'Submit' button will create a link with the 'Title' value 
of the review that any user can view.
    - If there is an error with any of the input values, there will be an error message explaining which input fields 
        need to be adjusted to appropriate/acceptable values.
- [ ] A search navigation bar must be present on all pages (routes) to be able to look for a specific route.

</details>

### View reviews on a route
* As a logged in/authorized user, when I'm on the home page ("/"),
    * I can click on a button that redirects to a route ("/routes/:routeId").
        * If there are reviews on the route, I can see the title of the reviews.
* When I click on the title of the reviews ("/routes/:routeId/reviews/:reviewId),
    * I will be redirected to the review in a form status with 
        * Title, Description, Rating,
        * and will see the userId of the use who submitted the review and the routeId.

<details>
    <summary>Acceptance Criteria</summary>

- [ ] Display 'Routes' tab in the navigation bar
- [ ] User can click on 'Routes' tab, redirecting to list of all routes
- [ ] User can click on an individual route
- [ ] The individual route page will render with a div titled 'Reviews' in an unordered list towards the bottom of the 
page
- [ ] User can click on the 'Title' of a Review, and redirect to a review (or keep URL the same, and expand the Review)


</details>

### Edit my reviews
* As a logged in/authorized user on the home page ("/"), 
    * I can click on a link to go to my profile page ("/users/:userId").
        * When there, I can see my reviews listed within a div labeled "My Reviews" 
	    * with the title of my reviews listed as anchored ULs.

    * If I click on a anchored title, I will be redirected to the review that I posted ("/reviews/:reviewsId").
	* I will be able to see an "Edit" button, that when clicked, will redirect to ("/reviews/:reviewsId/edit"), 
        * and a form showing the Title, Rating, Description fields with textareas/text fields for submission.
        * When all required fields are filled and changes are made, 
            * I can click on a submit button to POST my changes, 
                * and be redirected to the reviews page of the route ("/routes/:routeId/reviews").

<details>
    <summary>Acceptance Criteria</summary>

- [ ] After a User signs in, will be redirected to the home page
- [ ] User can click on their profile icon and be redirected to their profile page
- [ ] User can click on 'My Reviews' and be redirected to a list of the reviews by 'Title' they have contributed to routes
- [ ] User can click on a review to view, and be redirected to the page of the route/review
- [ ] User can click on their review, and click on a button called 'Edit'
- [ ] The same form page will render, allowing to make adjustments to the input fields
- [ ] When user is done, can click on 'Submit' button to submit changes
- [ ] If there is an error, user will be redirected to the same form page with an error message notifying what needs acceptable inputs
- [ ] If no error, user will be redirected to the routes page

</details>

### Delete my reviews
* As a logged in/authorized user on the home page ("/"),
    * I can click on a link to redirect myself to my profile page ("/users/:userId").
        * When there, I can see my reviews listed within a div labeled "My Reviews"
            * with the title of my reviews listed as anchored ULs
    * If I click on an anchored title, I will be redirected to the review that I posted ("/reviews/:reviewsId").
        * I will be able to see a "Delete" button, that when clicked, 
            * will populate a small message window within the browser, 
                * asking to confirm the deletion of the review with "Yes" and "No" options.  
	    * If "No" is clicked, then I will be redirected to the reviews page ("/reviews/:reviewsId").
	    * If "Yes" is clicked, then I will be redirected to the reviews page with my review absent 
                * from view ("reviews/:reviewsId").

<details>
    <summary>Acceptance Criteria</summary>

- [ ] Display a user icon/avatar in the top right corner of the page by the navigation bar
- [ ] User can click on their icon to navigate to their profile page
- [ ] User can click on 'My Reviews' and be redirected to a list of the reviews by 'Title' they have contributed to routes
- [ ] User can click on a review to view, and be redirected to the page of the route/review
- [ ] User will see a button 'Delete' at the bottom of the review page
- [ ] If clicked, User will see a message asking to confirm deletion of their post
- [ ] 'Confirm' and 'Cancel' options will populate
    - [ ] 'Confirm' will redirect user to route page with their review removed to reflect changes
    - [ ] 'Cancel' will redirect user to route page with their review still present

</details>