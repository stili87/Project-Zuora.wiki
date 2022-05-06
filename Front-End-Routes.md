## Front End Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## ZORA Splash
* All users come to the splash page to login or view questions without logging in. 
> `GET /`


## ZORA View
* A NON-logged-in-user or logged-in-user may see recent questions and answers
> `GET /home`
* A logged-in-user may see their profile page and questions, answers, and comments. 
> `GET /user/id:`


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
> `DELETE /questions/:id`

## ZORA Comments
* A logged in user may leave a comment on an answer
> `POST /comments`
* A logged in user may edit their own comment.
> `PUT /comments/:id`
* A logged in user may delete their own comment.
> `DELETE /comments/:id`

## ZORA Answers
* A logged in user may ask answer a question pertaining to a video game
> `POST /answers`
* A logged in user may edit their own answer.
> `PUT /answers/:id`
* A logged in user may delete their own question.
> `DELETE /answers/:id`


