## Front End Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## ZORA Splash
* All users come to the splash page to login or view questions without logging in. 
> `GET /`


## ZORA View
* A NON-logged-in-user or logged-in-user may see recent questions and answers
> `GET /questions`
* A logged-in-user may see their profile page and questions, answers, and comments. 
> `GET /users/id:`


## ZORA Account
* A NON-logged-in-user may view an account creation page
> `GET /users/register`
* A logged-in-user may edit their account - form
> `GET /users/edit/:id`

## ZORA Questions
* A logged in user may ask a question pertaining to a video game
> `POST /questions/add`
* A logged in user may edit their own question. Also can delete question on this page.
> `GET /questions/:id/edit`
* A logged in user may delete their own question.
> `POST /questions/:id/delete`

## ZORA Comments
* A logged in user may leave a comment on an answer
> `POST /answer/:id/comments`
* A logged in user may edit their own comment.
> `POST /answer/:answerid/comments/edit/:id`
* A logged in user may delete their own comment.
> `POST /answer/:id/comments/delete/:commentid`

## ZORA Answers
* Get a form to submit an answer.
> `GET /questions/:questionId/answers`
* A logged in user may ask answer a question pertaining to a video game
> `POST /question/:questionId/answers`
* A logged in user may edit their own answer.
> `POST /questions/:questionId/answers/:answerId`
* A logged in user may delete their own question.
> `POST /questions/:questionId/answers/:answerId/delete`


