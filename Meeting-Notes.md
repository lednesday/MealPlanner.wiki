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

Today, we spent our meeting session verifying what we all had done so far, and trying to work out how to connect all the pieces, such that the database could connect with the front-end display.