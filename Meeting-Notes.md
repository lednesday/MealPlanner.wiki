This page contains records of our meetings, which help give some insight on how we managed the project.

# 10/28/20 Notes

Meal plan owner makes a meal planning template (dinners for 7 days)	(Antonio)
	Python function: (num_days) -> list of Day objects

Day object instance variables: dict of Meal objects (default 3), cooks, menu items 

Cooks sign up for certain meals (Tuesday dinner, Wednesday breakfast)	(Lindsay)

	def add_cook (cook_id) -> list of Days now has cook_id added to Meals

Cooks input menu items (Salad: bean salad   Main course: Macaroni and cheese)	(Maxine)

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
Maxine: continue with backend
Bria: Flask

For the next week:
Antonio: learn about MongoDB, JSON, etc. and how to integrate with backend, with help from Maxine
Lindsay and Maxine: continue to flesh out backend, classes
Bria: get /something/ running on a server - Once a webpage is up, Lindsay start tricking it out

For now, let's not worry about multiple users (passwords, login, etc.) - just do the website for one person for now
