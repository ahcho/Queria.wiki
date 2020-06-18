
## `Frontend Routes`
```
components are organized as follows:

* Root
     * App
         * NavBar
         * (main component goes here)
         * Footer

The following routes, defined in App, will render components between NavBar and Footer.

* /
   * Mainpage

* /login 
   * SessionForm

* /signup
   * SessionForm

* /feed
   * QuestionIndex
       * QuestionIndexItem

* /users/:userId
   * ProfileComponent
   * QuestionIndex
        * QuestionIndexItem

* /questions/new
   * QuestionForm

* /questions/:questionId
   * QuestionShow

* /questions/:questionId/edit
   * QuestionForm
```
