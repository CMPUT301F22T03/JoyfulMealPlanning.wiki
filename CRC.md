# Data Model
## Ingredient
Responsibilities:
* Maintain details of an ingredient
  * brief description
  * best before date
  * location
  * amount
  * unit
  * ingredient category


Collaborators:
* [Recipe](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#recipe)
* [Ingredient List](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient-list)

## Recipe
Responsibilities:
* Maintain details of a recipe
  * title
  * preparation time
  * number of servings
  * recipe category
  * comments
  * photograph
  * list of ingredients
  

Collaborators:
* [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient)
* [Photo](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#photo)

## Ingredient List

Responsibilities:
* Stores a list of ingredients to display separately,
the list should display some key elements from:
  * brief description
  * best before date
  * location
  * amount
  * unit
  * ingredient category

* Allows ingredients to be added to the list

* Overflow menu
  * View Ingredient button
  * Edit Ingredient button
    * [Edit Ingredient Fragment](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#edit-ingredient-fragment)
  * Delete Ingredient button

* Allows ingredients to be deleted from the list

Collaborators:
* [Edit Ingredient Fragment](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#edit-ingredient-fragment)
* [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient)

## Recipe List

Responsibilities:
*Stores a list of recipes to display separately,
the list should display some key elements from:
  * title
  * preparation time
  * number of servings
  * recipe category
  * comments
  * photograph
  * list of ingredients
*Allows recipes to be added to the list
*Allows recipes to be deleted from the list
* Overflow menu
  * View Recipe button
  * Edit Recipe button
    * [Edit Recipe Fragment](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#edit-recipe-fragment)
  * Delete Recipe button

Collaborators:
* [Edit Recipe Fragment](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#edit-recipe-fragment)
* [Recipe](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#recipe)

## Edit Ingredient Fragment
Responsibilities:
* Allows user input to edit ingredient details
  * brief description
  * best before date
  * location
  * amount
  * unit
  * ingredient category
* Perform validation of the ingredient details
  * Ensure description is less than 30 characters.
  * Ensure location, category and unit are less than 20 characters.
  * Ensure best before date is a valid date.
  * Ensure amount is a valid Double.

Collaborators:
* [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient)

## Photo
Responsibilities:

* Maintains data for a digital image

Collaborators:
* [Recipe](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#recipe)

# UI Fragments

## Ingredients Fragment

Responsibilities:

* Holds the existing list of ingredients
* Create new ingredients and stores relevant data
* Allows the user to edit existing ingredients
* Allows the deletion of existing ingredients

Collaborators:
* [Ingredient](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient)
* [Ingredient List](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#ingredient-list)
* [Edit Ingredient Fragment](https://github.com/CMPUT301F22T03/JoyfulMealPlanning/wiki/CRC#edit-ingredient-fragment)

