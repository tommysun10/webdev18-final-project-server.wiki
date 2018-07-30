The idea we are going with is Food Recipe Website.

For our website, we will have 4 different types of users. An anonymous user, general user, professional user, and user admin. We will also have 3 different document objects. Anonymous users are users who do not log in. They have the ability to browse the website. General users are users with accounts (made via signing up), they can save recipes to their accounts along with the abilities of an anonymous user. Professional users are users who can both create and view recipes. Professional Users are created via the User Admin. Lastly, the User Admin is in control of all accounts and has the ability to change roles and delete accounts.

The overall document object will be the "Culture" which represents the different types of cultures our recipes can be. Then we have an enumeration of "Meal" where it can be a Breakfast, Lunch, or Dinner". Lastly, each meal will contain at least one recipe. 

Users (one of: anonymous, general, professional, user admin) can interact with Professional Users by viewing their recipes. Users have a "favorites" list which has a one to many relationship to recipes (one user can have many recipes on their list). Recipes and Cultures have a many to many relationship (a recipe can be of many cultures and a culture can have many recipes).

![](https://github.com/tommysun10/webdev18-final-project/blob/master/UML%20Diagram.jpg)