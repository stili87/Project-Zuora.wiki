# API Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Zora Questions
* A logged in user may delete or edit one of their own Questions, removing it from the list of visible Questions without causing a refresh/redirect.
* `DELETE /questions/:id`
* `PUT /questions/:id`

## Zora Answers
* A logged in user may delete or edit one of their own Answers, removing it from the list of visible Answers without causing a refresh/redirect.
* `DELETE /answers/:id`
* `PUT /answers/:id`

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