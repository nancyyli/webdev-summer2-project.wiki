# Cooking Social Media Platform

This is a social media platform designed specifically for home cooks who are passionate about cooking and want to share their experiences and knowledge with others. This platform will provide the option for either authenticated users or guest users to be able to browse through recipes posted by others. Users are able to comment, like or share recipes posted by others. The structure of posts will be tailored to a more recipe-friendly style, instead of the general social media posts. Guest users are able to scroll through a feed of recipes posted by others and comment, like or propose modifications for these recipes. Authenticated users have the same available functionality with the addition of being able to create, store and share recipes. Recipes are searchable by ingredients, cuisine, and author. Admin users can perform CRUD functions on all recipes and users on the site.

This recipe platform will be integrated with Facebook. Accounts are tied to Facebook accounts to leverage users' existing social networks to make recipe discovery and sharing easier. Another potential external API we are considering is Pinterest. We may be integrating with Pinterest for the same reason we are with Facebook, to leverage the interests and posts of existing Pinterest users. 

## UML 
Below are the link(s) to our UML models:

https://github.com/nancyyli/webdev-summer2-project/blob/master/design/data-model.png

## Tech Stack
Below is our tech stack which is subject to change:
React/Redux
Java/Spring Boot
MySQL

## Use Cases
Use Case # 1: Guest User browses for a recipe
   * User: Guest User
   * 1. Guest user signs on to recipe social media platform
   * 2. User searches for recipes based on ingredients
   * 3. User receives a page of search results containing posts with specified ingredient. 
   * 4. User browses through search page
   * 5. User can like and comment on recipes
   * 6. User can propose modifications
   * 7. User can also click on the name of author of recipe to view their profile page
Use Case # 2: Authenticated User creates a recipe post
   * User: Authenticated User
   * 1. Authenticated user signs on to recipe social media platform
   * 2. User clicks on "Create a New Recipe" button in header
   * 3. User puts in information for recipe, such as title, ingredients, type of cuisine, instructions, and optional images
   * 4. User clicks the "Save" button to save the recipe
   * 5. The recipe will now appear on User's profile page including search result pages if criterias match

## Wireframes
![Kooker registration page](https://preview.ibb.co/ndY88o/Screen_Shot_2018_07_29_at_7_25_37_PM.png)

![Kooker registration page](https://preview.ibb.co/ckBH18/Screen_Shot_2018_07_29_at_7_23_58_PM.png)