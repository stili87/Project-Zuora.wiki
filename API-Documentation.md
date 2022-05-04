## API Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## ZORA View
* A NON-logged-in-user or logged-in-user may see recent questions and answers
> `GET /`
* A logged-in-user may see their own posted questions
> `GET /user/questions`
* A logged-in-user may see their own posted answers
> `GET /user/answers`
* A logged-in-user may see their own posted comments
> `GET /user/comments`

## ZORA Account
* A NON-logged-in-user may view an account creation page
> `GET /users/create`
* A logged-in-user may delete their account
> `DELETE /users/:id`

## ZORA Questions
* A logged in user may ask a question pertaining to a video game
> `POST /questions`
* A logged in user may edit their own question.
> `PUT /questions/:id`
* A logged in user may delete their own question.
> `PUT /questions/:id`

## ZORA Answers
* A logged in user may ask answer a question pertaining to a video game
> `POST /answers`
* A logged in user may edit their own answer.
> `PUT /answers/:id`
* A logged in user may delete their own question.
> `PUT /answers/:id`

## ZORA Likes
* A logged in user may like a question
>`POST /questions/:id/like`
* A logged in user may unlike a question
>`DELETE /questions/:id/like`
* A logged in user may like an answer
>`POST /answers/:id/like`
* A logged in user may unlike an answer
>`DELETE /answers/:id/like`
* A logged in user may like a comment
>`POST /comment/:id/like`
* A logged in user may unlike a comment
>`DELETE /comment/:id/like`
