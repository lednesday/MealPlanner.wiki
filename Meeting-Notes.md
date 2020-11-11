This page contains records of our meetings, which help give some insight on how we managed the project.

# 10/28/20 Notes

Meal plan owner makes a meal planning template (dinners for 7 days)	(Antonio)
	Python function: (num_days) -> list of Day objects

Day object instance variables: dict of Meal objects (default 3), cooks, menu items 

Cooks sign up for certain meals (Tuesday dinner, Wednesday breakfast)	(Lindsay)

	def add_cook (cook_id) -> list of Days now has cook_id added to Meals

Cooks input menu items (Salad: bean salad   Main course: Macaroni and cheese)	(Max)

	def input_meal (Meal) -> 

	Recipe object(s) (ingredients, quantities)


Cooks input actual recipes 
Cooks include ingredients lists 

Program compiles ingredients into master shopping list

Bonus features: Adjust ingredient quantities for number of people eating

What do Day and Meal objects look like? (how is the data structured?)
Create a web app
Flask: Web interface asks a simple query e.g. how many days?
Repo: Lindsay will set up 

# 10/30/20 Notes

data persistence (MongoDB, JSON?)
hosting/server (Flask, Heroku)
backend
front end layout (html, css, javascript (Jinja))

Antonio: continue with backend
Lindsay: front end, continue with backend
Max: continue with backend
Bria: Flask

For the next week:
Antonio: learn about MongoDB, JSON, etc. and how to integrate with backend, with help from Max
Lindsay and Max: continue to flesh out backend, classes
Bria: get /something/ running on a server - Once a webpage is up, Lindsay start tricking it out

For now, let's not worry about multiple users (passwords, login, etc.) - just do the website for one person for now

# 11/2/2020 Notes

Antonio has done a lot with MongoDB and classes and methods and functions

We can make the repo public so we can use the wiki function

Would be nice to see a sketch of the way the data relates

How many classes? Day, Meal, Cook, Dish

Bria has basic Flask going: app.py

Lindsay will work on a basic html input form that Antonio has sketched out and posted on Slack

Let's push more things to the main branch so we can work on getting the different pieces working together

Max can work on the wiki and the README file

Max will keep working on adding dishes/recipes

Lindsay will keep working on adding cooks

Antonio and Max will keep working on expanding the backend - adding recipes as an object?
Antonio will keep adding functions; Max will look over the code and add classes

Week's focus: get all of the pieces working together

# 11/6/2020 Notes

General discussion of front-end layout, backend organization of data, where we are and possible enhancements. The bulk of tonight's work was on getting the backend and the frontend to communicate.

Bria did some on-the-spot revisions to use our testentry.html form. Antonio will work this evening to get the backend working with the data that's entered in testentry.html form. Lindsay will rough out a testdisplay.html form tonight or by midmorning tomorrow that will display data that comes from the database. And we're all working to clean up the main branch of the repo! We want to keep our working codebase in the mealPlannerApp directory. Max continues to put our old notes into the GitHub wiki.

# 11/9/2020 Notes

To get MVP:

1: push latest backend to main branch, mealPlannerApp directory (Antonio and Max) - DONE!
2: Adjust data structure so Mealplan is an object with a title and an array of Days (Max)
3: get Flask routes for index (home), newplan, signup, editmenu (Bria)
4: sketch out design for editmenu page (Antonio, Lindsay)
5: refine home page: landing, about us, plan selector (Lindsay)
6: write JavaScript stuff for web pages; refine web pages (Max, Lindsay)
7: get home, newplan, signup, editmenu actually working together with backend (all of us?)
8: host on Heroku 

And meanwhile…
work on more menu functionality
work on document styling (CSS)

If we have time
user login, custom URL
more recipe functionality

