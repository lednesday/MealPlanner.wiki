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

### Week 2

With the flurry of work on the backend, I thought it would be better and less confusing if I focus my attention on the front end. I made a basic html entry form and display form at Antonio's request for backend/frontend integration testing. I also roughed in a CSS stylesheet and got it working with base.html. While I waited for frontend/backend integration, I started working through MDN lessons on web forms, modifying my base.html and CSS stylesheet as I learned.

### Week 3

I worked some more on the stylesheet and wrote html templates for creating a meal plan and for cooks to signup and enter menu items: newplan.html and signup.html. Unfortunately, signup.html relies on receiving information from the backend, and I couldn't figure out how that was happening, so I couldn't really see what signup.html would look like with real data in it. From there, I ran into some frustrating problems. Tuesday morning I could no longer run flask. Then I got confused about all the different branches in our git repo. Things seemed to be changing faster than I could keep track of. So since I felt like I really couldn't proceed developing the frontend html templates, I re-worked the styling: created a new and better template and did some more revisions with the stylesheet. I also wrote a better index.html. But most of my time was spent trying to figure out what git branch I should be on, why I couldn't run flask any longer, deleting my local files and cloning from the repo again at my teammate's suggestion, installing pymongo and other requirements over and over at another teammate's suggestion, etc. Finally on Friday night we got things working on a branch (it turned out I needed to install mongodb in a different way), and we were working to get a working branch with all of our work functioning together moved to our main branch. Our plan (I thought) was to get help from our professor on Monday to finish that process, and then finally I could get back to work on the html documents.

### Week 4

Turns out the plan apparently wasn't to meet with our professor. But Monday night we got a sort of working version on our main branch. It sort of works in that it can read information in from newplan.html to the database, but my webpages (e.g. signup.html) can't pull information in from the backend. I asked for a description of the way the data is organized when it's passed from the backend (so I can use it that way in Jinja templates), and to add some kind of database query into our flask routes for the different pages that need backend information to display.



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

### Week of Nov 16-20

The functions are ready to go. I am ready to work on linking the page templates for cook and dish with their respective classes and databases through Flask. I also plan on actually getting some documentation written up, since we have a clear idea of what the final product (at least for the deadline) will look like.

# Bria

### Nov 4, 2020:
Worked with Lindsay to get the web page up and running on the flask server. Had a minor bug with the Jinja template inheritance, but it was recovered by adding quotations to base.html in the inheritance call.

### Nov 5, 2020:
Completed the code to save the plan name, start date, and end date in their own text files. Also saved the breakfast, lunch, dinner, and snacks checkboxes as True or False variables. 

### Nov 20, 2020:
Deployed the Meal Planner App onto Heroku. It is not functional on Heroku because our Mongodb Atlas database needs to be set up and connected with the app. 