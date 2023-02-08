List of frontend routes that a user can access and interact with

## / (Homepage)
 - Information about our website
 - List of pre-made trivia games for users to play
 - List of user made trivia games for logged in users to play
 - Search Bar that can filter the shown games by name, category or difficulty

## /login
 - This page displays the login form

## /signup
 - This page displays the signup form

## /gamefaqs
 - Menu that displays some information about the site
 - Clarifies what you can within the app

## /profile/:id
 - Displays information about the profile user
 - Shows a list of games and comments the user has made
 - If the session user is the owner of the profile, they can edit/delete and create trivia packages here.
 - Ability to edit/delete reviews 

## /triviapackage/:id
 - Displays information about the trivia package queried by id
 - User can generate/add/edit/delete questions to their game here

## /gameoptions
 - 2 Players must choose a character/avatar here
 - Once both characters are selected, the user can click the FIGHT button to move on to the battle screen

## /gamebattle
 - Game screen of the app. 2 players take turns answering questions and try to get the opponents hp to zero
 - Game ends when one players hp falls to 0. Moves directly to the game over page

## /gameover
 - Displays the game over logo and a user can add a review here
 - A user can only make one review per package and save 1 game history per match
 - Owner of the game can not make a review on their own package
