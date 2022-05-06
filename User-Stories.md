# USERS

## Splash Page

## Sign Up
As an unregistered user, I want to be able to CREATE an account to sign in in order to interact with the web application.

**Acceptance Criteria**
* When I’m on the `/signup` page:
* Signup form includes space for Full Name, email, biography, credentials, username, and password.
* If invalid data is entered the user gets an error message.
* User is automatically logged in so I can access the site’s functionality.

## Demo User
*As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.

* * When I'm on either the `/signup` or `/login` pages:

* * I can click on a Demo User button to log me in and allow me access as a normal user.

* * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log in
As a registered and unauthorized user, I want to be able to log-in to the website via a log-in form.
**Acceptance Criteria
 * When I'm on the /login page:
 ** I would like to be able to enter my email and password on a clearly laid out form.
 ** I would like the website to log me in upon successful completion of the log-in form.
 *** So that I can seamlessly access the site's functionality
 ** When I enter invalid data on the log-in form:
 *** I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
 **** So that I can try again without needing to refill forms I entered valid data into.


## Log Out
**Acceptance Criteria**
 * As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
        ** While on any page of the site:
             ** I can log out of my account and be redirected to a page displaying recent questions.
               ** So that I can easily log out to keep my information secure.

## Profile Page
As a logged in Zoran, I would like to see my posted questions and answers as well as edit or delete them.

**Acceptance Criteria**
* A user can go to a profile page showing recent questions and answers.
* A user can edit or delete their questions and answers from their profile page. 
* A user can delete their profile from their profile page.

## Viewing Content without Logging In
As a potential Zoran, I would like to be able to browse commonly asked video-game-related questions and answers to determine the value becoming a Zoran might offer.

**Acceptance Criteria**
* There is a home page that shows the most recent questions and answers that a non registered user can view. 
* A non-registered user cannot post questions, answers, or comments. 

## Asking Questions
As a Zoran, I'd like to be able to make inquiries particular to my needs so that I can gain value from the knowledge base of the Zora community.

**Acceptance Criteria**
* There is a page where a logged in user can ask a question
* Questions are posted on the main page for all users to see
* Questions can be tagged with a particular game.
* If a question does not meet certain criteria (too long, or too short etc) an error is displayed. 
* User should be redirected to the main page which shows the new question. 

## Answering Questions
As a Zoran, I'd like to be able to submit and edit answers to questions in order to contribute my own knowledge to the community.

**Acceptance Criteria**
* When I'm on the /home or a user's page I can write and submit an answer to a question
* Answers are posted on the main page for all users to see.
* If an answer does not meet certain criteria (too long, or too short etc) an error is displayed. 
* User should be redirected to the main page which shows the question and the answer if not already on the /home page. 
* If on the home page, the page updates without a refresh

## Commenting on Answers
As a Zoran, I'd like to be able to comment on answers in order to disagree or add context to an answer.

**Acceptance Criteria**
* Button to add comment on answer.
* Comments are shown under the answer.

## Editing or Deleting Comments
As a Zoran, I'd like to be able to edit or delete my comments.

**Acceptance Criteria**
* Button to edit comment. Button to delete comment. 
* Displays comment form containing previously committed text.
* Replaced comment in place or removed comment entirely.

## Tags on Questions
As a Zoran, I'd like to be able to apply _tags_ to my questions to increase visibility to increase likelihood of garnering quality answers.

**Acceptance Criteria**
* Field to add tags to questions in question form.

## Searching by Tags
As a Zoran, I'd like to be able to search questions by tags.

**Acceptance Criteria**
* Ever-present sidebar with list of all Tags which are links to a new page listing each question containing that tag.

## Adding Likes
As a Zoran, I'd like to be able to like questions and answers I find most helpful and see how helpful my answers are, compared to others.

**Acceptance Criteria**
* "Like" button on each question and answer that will increase a number on the page for the number of likes.

## Removing Likes
As a Zoran, I'd like to be able to remove my like from a previously liked question or answer.

**Acceptance Criteria**
* Clicking the "like" button on a post user has already "liked" will remove the "like" from that post.