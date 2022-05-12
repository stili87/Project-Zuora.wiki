# API Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Zora Questions
* A logged in user may delete or edit one of their own Questions, removing it from the list of visible Questions without causing a refresh/redirect.
* `DELETE /questions/:questionId(\\d+)/delete`
* `PUT /questions/:questionId(\\d+)/edit`

## Zora Answers
* A logged in user may delete or edit one of their own Answers, removing it from the list of visible Answers without causing a refresh/redirect.
* `DELETE /questions/:questionId(\\d+)/answers/:answerId(\\d+)/delete`
* `PUT /questions/:questionId(\\d+)/answers/:answerId(\\d+)`