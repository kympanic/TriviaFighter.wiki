Battle your family and friends by testing your trivia knowledge! 

##  1)Account Login/Logout/Signup/Demo
- Users can sign up, log in, and log out
- Users can use a demo login
  * Create/edit/delete trivia packages
  * Create/edit/delete trivia questions
  * Create/edit/delete reviews on trivia questions

##  2)Trivia(trivia question)
- Logged in users can create/edit/delete trivia questions
- Trivia questions will be created in conjunction with trivia packages. Each package will need 20 questions to be playable
- User can choose their own questions and answers or generate questions from an external api depending on the category of the trivia package
  * If they add less than 20 questions they can save later for completion.
- Any question that has an average rating of less than 1.5 will be deleted automatically
  * All questions(including ones taken from an api) will have a default rating of 3 when created

##  3)Reviews
- Logged in users can create/edit/delete reviews on individual trivia questions
- Only the owner of the review can edit and delete their reviews
- Average rating for each question will be calculated by the (sum of review ratings/length of ratings)
  * Any question that has an average rating of less than 1.5 will be deleted automatically
  * Users can select a rating between 1-5

##  4)Trivia Packages
- User can create/delete their trivia packages
  * Trivia packages are the "container" for your trivia questions
- Each package will have trivia questions attached to them
  * Packages must have at least 20 questions or it will be available for play
  * If deleted, all corresponding trivia questions and comments will be deleted


##  5)Search Bar
- Search through all trivia cards in the homepage by name/category/difficulty
- Home page renders the trivia packages by users input in the search bar

## 6)Battle Page/Animation
- User can battle another player locally by answering trivia questions
- Each user will pick a character with different stats, most importantly hp
- The trivia questions displayed will be from the trivia package that the user has selected
- Depending on if the player got the question correct, player 1 or 2 will attack or take damage 
- Once one players hp is down to 0, the battle will end

##  7)Hosting on Render

##  8)Production README
- Brief explanation of what the app is and does.
- How to start development environment
- Technologies used
- Link to live site
- Link to Wiki docs
- Demonstration of 2 full crud features plus any extra features
- Discussion of challenges
-Code snippets to highlight any coding challenges met

## Bonus
### Favorites
- Session user can favorite or unfavorite a trivia card from the homepage or the owner of the trivia cards profile page
- List of favorite trivia cards renders on the session users profile page

### Multiplayer
- Online players can challenge a player to a match

