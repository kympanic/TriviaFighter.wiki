## The Trivia Fighter app uses the following list of API routes to dynamically update web pages

## Trivia

- A logged in user can view all of the trivia questions in each trivia package
 * GET **api/trivias**
- A user create a trivia question
 * POST **api/trivias**
- User can edit a trivia question by id
 * PUT **api/trivias/:id**
- User can delete a trivia question by id
 * DELETE **api/trivias/:id**

## Reviews

- A logged in user can view all of the reviews for each trivia package
 * GET **api/reviews**
- A user create a review
 * POST **api/reviews**
- User can edit a review by id
 * PUT **api/reviews/:id**
- User can delete a review by id
 * DELETE **api/reviews/:id**

## Game Data

- A logged in user can view all of the game data from games users have played
 * GET **api/gamedatas**
- After a match, game data is recorded
 * POST **api/gamedatas**

## Trivia Package

- A logged in user can view all of the trivia packages
 * GET **api/triviapackages**
- A user can create a trivia package
 * POST **api/triviapackages**
- User can edit a trivia package by id
 * PUT **api/triviapackages/:id**
- User can delete a trivia package by id
 * DELETE **api/triviapackages/:id**

## User

- A logged in user can get all trivia packages for a user by id
 * GET **api/users/:id/triviapackages**
- User can get all the reviews for a user by id
 * GET **api/users/:id/reviews**
- User can edit their profile name and picture
 * PUT **api/users/id**
