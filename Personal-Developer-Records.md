This page is for developers to keep track of what we have been working on as time goes by.

# Lindsay

### Week 1

Following our first meeting on Wednesday 10/28, our team started work on backend; Antonio on user creation of a Mealplan, me on adding Cooks to Meals, and Max on adding Dishes to Meals. 

I made a Cook class (and a User class for later use, although for our first prototype we're not worrying about multiple users) and started on some functions to add and remove Cooks from Meals. My work was modeled on Antonio's work with the Day and Meal classes and related functions and methods. 

However, once I started thinking about adding/removing Cooks to Meals, I got confused about data persistence. Discussions on Slack confirmed that Antonio is also wresting with this issue.

We added Bria to our team and met again on Friday 10/30. We're probably going to go with encoding our information as JSON objects and then storing them in MongoDB, since that's what Antonio is most familiar with.

Antonio will look more into database structure, with Max to help. Bria will be mostly responsible for Flask stuff. We'll probably post on Heroku, since that's what Bria and I are both familiar with and we both found it easy on our last project. Max, Antonio, and I will contiue to work on our backend goals aiming for having them drafted in the coming week. I'll be responsible for front-end stuff (html, css), but this isn't a priority yet.

Over the weekend I felt stuck on the backend until we figure out how we're storing and access persistent data, so I started working through the awesome tutorials that Antonio recommended: https://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-iv-database

I also made base.html and index.html (the idea for base.html comes from the above tutorial), put them in a templates directory, and figured out how to push just those items to our main branch. I also made a virtual environment on my machine that should come in handy when we host on Heroku.

# Antonio

### November 2

File data_mongo.py added. It is a revision from the entry.py and helpers.py. This new version use exclusively mongodb, eliminating the need to use classes. It is easier to use for now but may get more complicated as more details are added (cooks, recipes).

Added: Preview_structure.png - How one day record in mongo looks like.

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

# Bria

### Nov 4, 2020:
Worked with Lindsay to get the web page up and running on the flask server. Had a minor bug with the Jinja template inheritance, but it was recovered by adding quotations to base.html in the inheritance call.

### Nov 5, 2020:
Completed the code to save the plan name, start date, and end date in their own text files. Also saved the breakfast, lunch, dinner, and snacks checkboxes as True or False variables. 