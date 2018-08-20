### Use Case 1: 
To test the user relationship, log in as a general, professional, or admin user. Visit another user’s profile by selecting a recipe and going to that chef’s profile page. Click the follow link and see logged in user’s username appear in that chef’s “followers” list. Navigate to the logged in user’s profile page and see the newly followed user’s username in the “following” list. To unfollow a user, select the user you wish to unfollow in the logged in user’s following list and click the “Unfollow” button for that username. See that the unfollowed username disappears from the current user’s following list. Navigating to the unfollowed user’s page (by selecting them as a chef again from a recipe) shows that the logged in user no longer exists in the chef’s “followers” list. 

### User Case 2: 
Any user (logged in or not) can search for existing recipes. Select a cuisine and type into “search” field a recipe name or part of the name to see what recipes have been posted within that cuisine that match (partially) the search input. 

### Use Case 3: 
Any user (logged in or not) can view a recipe and cuisine. Reach the home page by selecting the “Yummy” logo in the top left-hand corner. Once on the homepage, a user can interact with a cuisine by selecting a cuisine and viewing the recipes associated with the chosen cuisine. A user can view a recipe by selecting a recipe that belongs to a cuisine by clicking anywhere on the recipe tile. 

### Use Case 4: 
A logged in user can view the recipes that they have interacted with. A user can like any recipe created by a different user. A user’s list of liked recipes will display on that user’s profile page. Navigate to a user’s profile page by accessing their page through a list of followers/following or from a recipe page when the user is a chef. 

### Use Case 5: 
A logged in user can follow another logged in user. Users that follow each other will appear in each other’s follower/following lists on the user’s profile pages. 

### Use Case 6:
To test the user to domain object relation, log in as any user role. Then, click a cuisine and view a recipe (click on it). You will have the ability to like a recipe. When you visit your profile the liked recipe will now show up on the profile page.

### Use Case 7:
On the homepage, clicking a cuisine will render all the recipes for that cuisine.

### Use Case 8:
To test an admin adding a user, log into the admin account (username: admin, password: admin), then go to Admin controls(https://webdev-final-project-angular.herokuapp.com/admin). Fill in the fields on top (username and password are required). Press "Create" to make the user.

### Use Case 9:
To test an admin showing all users, log in into the admin account (username: admin, password: admin), then go to Admin controls(/admin). All users should be listed.

### Use Case 10:
To test an admin updating a user, log in into the admin account (username: admin, password: admin), then go to Admin controls(/admin). From there, press "Update" on a different user. The fields above will populate. You can change these fields. Press "Save" to save the update.

### Use Case 11:
To test an admin removing user, log in into the admin account (username: admin, password: admin), then go to Admin controls (/admin). From there, press "Remove" on a different user and the user will be deleted.
