This page is for developers to keep track of what we have been working on as time goes by.

# Lindsay

### Week 1

First team meeting 10/28; I started work on backend adding Cooks to Meals, making a Cook class based on Antonio's model. Discussed data persistence with teammates and we'll probably need to incorporate a database. Most likely we'll encode our information as JSON objects and store them in MongoDB. Added Bria to team. Friday team meeting: we'll probably host on Heroku. For now I'm working on back-end with Max and Antonio while Bria works on Flask stuff. Later in the project I'll do html, css, etc. 

Worked through much of this tutorial: https://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-iv-database, and drafted base.html and index.html and put them in a templates directory.

### Week 2

With the flurry of work on the backend, I thought it would be better and less confusing if I focus my attention on the front end. I made a basic html entry form and display form at Antonio's request for backend/frontend integration testing. I also roughed in a CSS stylesheet and got it working with base.html. While I waited for frontend/backend integration, I started working through MDN lessons on web forms, modifying my base.html and CSS stylesheet as I learned.

### Week 3

Got stuck because of needing to install MongoDB but not knowing it and also unable to view html documents without integration with Flask and backend and also some Git confusion. Drafted newplan.html and signup.html, worked more on the CSS stylesheet, improved index.html. In our Friday team meeting we got the different pieces working on a single branch, so now I can view my html documents.

### Week 4

Monday night we got a sort of working version on our main branch. It can read information in from newplan.html to the database, but webpages (e.g. signup.html) can't pull information in from the backend yet. Worked on signup.html, drafted recipe.html and cook.html but got hung up on adding items one at a time. Found some javascript that only kind of worked. Did some more cosmetic changes with CSS.

### Week 5

Worked through entire site, page by page, and made a list of things to be tidied up. Tidied them up; mostly cosmetic changes, improvements to the CSS stylesheet, copy editing the webpages, etc. Wrote user guide, front end testing checklist, and usage section of README. 

# Antonio

### November 2

File data_mongo.py added. It is a revision from the entry.py and helpers.py. This new version use exclusively mongodb, eliminating the need to use classes. It is easier to use for now but may get more complicated as more details are added (cooks, recipes).

Added: Preview_structure.png - How one day record in mongo looks like.

###  - 10-13-20:
We decided to use classes to create dictionaries to get the data ready for storage. It may seem that doing just pure functions to control the data in and out of mongodb would be better, but to extend the project, classes comes along handy.
I manage to put all the folder structures as we wanted after studying an example code. I deleted the __init__.py and route.py while copying the whole code from route.py to app.py. I changed the flask variable from mealPlannerApp to app. On line 26 in app.py, I found "# mealPlanner.config["TEXT_IMPORT"] = "./static/uploads", which I guess it was used for project1 and I don't what is its function, so I commented it out.
I moved the "app = Flask(__name__)" (line 10) from the old __ini__.py and changed "app.run(debug=True)" on line 98 from mealPlanner to app. I left the folder Database and its files since they are needed to test the current state of the program. Tested in Windows, Mac, and Ubuntu.

* the program needs to have installed MongoDB (different than pymongo).  https://www.mongodb.com/try/download/community

To run it (with the dropping list, for now) you need to:
  - Go to the top folder and run recipe_database.py and cook_database.py that are in the Database folder (to add test data to be displayed in the drop lists).
  - Go to mealplannerapp folder and run "flask run" and see the result on the browser.

###10-17-20
Still working on the database, I am developing the mealplanner database, which holds one meal planner for several days (each of which holds meals, cooks, and dishes). Started connecting the database with flask and getting some data from the website to the database and viceversa. 

### 10-20-20
I have been working on the signup page to give it some functionality, like be able to add info from the same page, delete, etc. I worked on some of the  javascript parts of signup page. Added droplist pulling data from the database. i.e It will show you the name of all the people registered as cooks for the selected mealplanner.



# Max

### First half week: Oct 28 to Nov 1, 2020:

The first days, we met to decide the structure of our program. I was to write the function (or functions) that would allow menu items to be input into a
Meal. However, Antonio realized that for the app to be functional, we would need to store all the information in a Database.

After this, I decided to leave that for the time being, and instead would look into databases, particularly how to work with MongoDB.

### Nov 2 - 4, 2020:

With my new MongoDB knowledge, and some helpful examples Antonio pushed to the repo, I created a Dish and Cook class to replace the placeholder strings, and I also modified the Day and Meal classes to account for this change. After this, we could create Dish and Cook objects and put them into the database, and I added some methods to output their names for display purposes.

### Nov 6-8

After our meeting on Friday, we decided we wanted to make sure that the database and the display on the front-end could communicate, so we spent that session examining what we had and how to tie it together. After Antonio got it running, he asked me to test it on Ubuntu. After we confirmed it works, we moved on to trying to get a format working for Dish recipes.

### Nov 9-11

We decided that we wanted to have multiple Mealplanner objects, so I made a basic MealPlan object that Antonio later took and expanded.

### Nov 12-15

After we had a meeting to regroup and relocate ourselves on the same page again, we began planning out the outline of the application. We decided on a Welcome page, a Meal Planner creation page, a Modification page, and pages to add cooks and dishes. I've been working on writing some functions to prepare our linking with the front-end so that once the pages are designed, we can send dishes and cooks over to the database.

### Week of Nov 16-20

The functions are ready to go. I am ready to work on linking the page templates for cook and dish with their respective classes and databases through Flask. I also plan on actually getting some documentation written up, since we have a clear idea of what the final product (at least for the deadline) will look like.

### Nov 22-24

Aided Antonio and Bria with some final bug screening and patching, and helped get everything ready and connected for the final product. I also spent most of Monday (23rd) writing up documentation, now that we have a final version of the app.

# Bria

### Week 1: Oct 28th - Nov 1

### Oct 28th:
I joined the group and we had our first meeting in order to get me up to speed with what they were planning. Since I had the most experience with Flask and Heroku I was designated to work on the front end. 

### Week 2 Nov. 2 - Nov. 8:

### Nov. 2:
I created the meal planner app. It is called mealPlannerApp. It has a routes.py file for all of the routes in the app. It has a requirements file called requirements.txt that contains everything that needs to be installed to run the app. It also has an __init__.py file that initiates the app. 

### Nov 4:
Lindsay was also designated to work on the front end so we met over zoom to get the web page up and running on the flask server. Since she wanted to learn Javascript and Jinja it was decided that she would make the webpages and I would handle connecting them to flask and grabbing all of the user input to work with the backend. We had a minor bug with the Jinja template inheritance, but it was recovered by adding quotations to base.html in the inheritance call in the subsequent HTML pages.

### Nov 5:
On this date I completed the code to save the plan name, start date, and end date. They were saved in their own textfiles. I also saved the breakfast, lunch, dinner, and snacks checkboxes as True or False variables. 

### Nov 6: 
During the meeting I got testentry.html route running so that they could begin testing their code.


### Week 3 Nov. 9 - Nov. 15

### Nov. 12:
I added the outline of routes for index.html, newplan.html, signup.html to routes.py.

### Nov. 13:
We decided to condense my code from routes.py to the app.py that Antonio had been coding in. So we deleted routes.py and kept app.py. The information in __init__.py and my version of app.py were also put in to Antonio's version of app.py. So those three files became one. 

### Week 4 Nov. 16 - Nov. 20

### Nov 16 - 18:
During this week I began looking into how to host our app on Heroku. Since we are using Mongodb I would have to figure out how to create a mongodb atlas account and set up a database. 

### Nov. 19:
I created my own Mongodb Atlas account and set up a database to switch our app over to when it is time to deploy on Heroku. I also created a new Heroku app named meal-planner-app1 and created a Procfile. 

### Nov 20:
Deployed the Meal Planner App onto Heroku. It is not connected to our github because I am not the administrator, so I just cloned it fot the time being. It is also not functional on Heroku because our Mongodb Atlas database needs to be set up and connected with the app. 

### Nov. 21:
I updated the recipe.html page so that it now has an add ingredients button, so you can add more ingredients to a recipe. Also Antonio mentioned that he needed a text box for the meal plan name in order to add the recipe to the correct meal plan so I added that too. 
The formatting for the add ingredients button is still incorrect and when I add a new ingredient it clears out the previous entered ingredients. Those bugs still need to be worked out. 

### Nov. 22:
Antonio figured out how to fix those bugs. So now that those are fixed I worked on getting that information and stored the plan name, recipe name, and servings saved as variables. The ingredients are saved as a list of tuples, and the directions allergens, and special restrictions were saved as variables as well.

I figured out how to connect the database to our app and am now waiting for the final version of the app so I can connect the database and test it to make sure it is working properly. 

### Week 5 Nov. 23 - Nov. 25

### Nov. 23:
During our meeting I wrote a route for the displayrecipe.html page so Lindsay could begin editing that page. 
