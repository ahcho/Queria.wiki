## Backend Routes
## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

## ` users `
* GET /api/users - returns the user information of displayed chirps and for the User Search feature
* POST /api/users - sign up
* DELETE /api/user/:id - delete a user

## ` session `
* POST /api/session - log in
* DELETE /api/session - log out

## `questions`
* GET /api/questions - show relevant questions (filtered by data/params)
* GET /api/questions/:id - show one question
* POST /api/questions - create a question 
* PATCH /api/questions/:id - edit a question
* DELETE /api/questions/:id - remove a question

## `answers`
* GET /api/:question_id/answers - show relevant answers (filtered by data/params)
* POST /api/:question_id/answers - create an answer 
* PATCH /api/:question_id//answers/:id - edit an answer
* DELETE /api/:question_id/answers/:id - remove an answer

