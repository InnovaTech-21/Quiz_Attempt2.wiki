> Written in the form:
> - [x] User Story
> * Acceptance Test

# Sprint 1

- [x] As a logged out user, I want to login to the system (by entering my username and password) so that I can be directed to the dashboard.
* Given that I am a registered user and I have the correct username and password, when I enter my details (username, password) and click the login button then I should access the system and be shown the dashboard/hub.

- [x] As a registered user, I want to reset my password if I have forgotten it so that I can gain access to the system.
* Given that I am a registered user and I have the correct username but forgot my password, when I enter my new password and click submit then the system should update my data and show the dashboard/hub.

- [x] As a new user, I want to register for the web application (by creating a username and password) so that the system can remember my data.
* Given that I am a new user and want to register, when I enter my username and password then I am registered successfully and able to login.

- [x] As an authenticated user, I should have access to the hub/main page so that I can use the systems features and access its pages.
* Given that a registered user has logged in to the app, when the user has successfully logged in, then the user should be able to access the hub/main page.

# Sprint 2
- [x] As a logged in user, I want to access the hub/menu page so that I can create a new quiz or attempt an existing one.
* Given that I have successfully logged in and I am on the menu page, then I have the options of creating a new quiz or attempting an existing one.

- [x] As a user, I want to create a new quiz (enter specific details) so that I (and other people) can attempt it.
* Given that I am a user when I click create quiz and complete the quiz information, then the quiz will be added to the database and I will be allowed to enter questions and answers.

- [x] As a user, I want to create new questions (multiple choice, answer, image based) and answers for a quiz so that a user can attempt the quiz.
* Given that I am a user on the menu page when I create quiz and enter the question and answer then it will be stored on the system.

- [x] As a user, I want to tag the quizzes I create so that they can be found in their categories.
* Given that I am a user who has created a new quiz, when I select the category then the system will save the quiz under that category.

- [x] As a user, I want to search (select quiz category) for quizzes in a specific category so that I can attempt it.
* Given that I am a user who has selected to attempt a quiz, when I select a category then the specific quizzes will be shown and I will be allowed to complete it.

- [x] As a user, I want to attempt completing (answering) a quiz. 
* Given that I am a user and have selected to attempt a quiz when I click on a quiz then I will be allowed to complete it. 

# Sprint 3
- [x] As a user on the landing page, I want to see quizzes so that I can attempt it once I am logged in.
* Given that I am a user on the landing page who wants to attempt a quiz, when I login then I can attempt the quiz. 

- [x] As a user creating a quiz, I want the option of adding an image so that users attempting the quiz can see the image above the question title and have  a visual associated with the quiz.
* Given that I am a user, when I am creating a quiz and add an image then the image will appear above the question title on the landing page.

- [x] As a user who has logged in, I want to see the number of quizzes I have completed displayed on my home page so that I can track my progress.
* Given that I am a user who has logged in when I view my home page then I should see the number of quizzes I have completed.

- [x] As a user who has attempted a quiz, I want to know how well I did on a quiz so that I can view my results and improve. 
* Given that I am a user, when I have completed a quiz then I should be shown a mark that indicates how well I did on the quiz.

- [x] As a user, I want to view summary statistics for the quizzes I have created that other users have completed, so that I can track the performance and popularity of my quizzes.
* Given that I am a user who has created quizzes when I click view quiz stats then I should see a list of quizzes that I have created and their statistics displayed. 

- [x] As a user creating a quiz , I want the ability to set a timer for the quiz so that it automatically submits and displays a mark when the timer runs out.
* Given that I am a user when I am creating a quiz, then I have the option of adding a timer.

- [x] As a user creating quizzes, I want the ability to set pre-requisite quizzes so that my quiz can only be taken by other users who have completed the specified pre-requisite quizzes, otherwise it will be locked.
* Given that I am a user, when I am creating a quiz, then I should have the option to specify pre-requisite quizzes that need to be completed before attempting my quiz.

- [x] As a user creating a quiz, I want to review my quiz so that it is correct and other users can attempt it.
* Given that I am a user creating a quiz, when I am finished entering the questions and answers then I should be able to review my quiz.


# Sprint 4 

- [x] As a user who has logged in, I want to view summary statistics for quizzes, so that I can track the performance and popularity of them.
* Given that I am a user who has logged in when I click view quiz stats then I should see a list of quizzes and their statistics displayed. 

- [x] As logged in user, I want to attempt a random quiz from those that have already been created so that I can have an enjoyable and challenging experience. 
* Given that I am a user who has logged in, when I click random quiz then I want to attempt the quiz. 

- [x] As a user who is creating a new quiz, I want to be able to autogenerate questions and answers using ChatGPT so that I can quickly create a new quiz. 
* Given that I am a user creating a new quiz, when I select the option for ChatGPT to create my quiz then I should see an autogenerated list of questions and answers.

- [x] As a user who has completed multiple quizzes, I want to be able to view my ranking (by various statistics) so that I can track my performance and compare it with others.
* Given that I am a user who has completed multiple quizzes, when I click on ranking then I will be able to view my position relative to other users. 

- [x] As a user who has completed a quiz, I want to be able to rate the quiz on a five star basis so that I can provide feedback on my experience. 
* Given that I am a user who has completed a quiz, when I rate the quiz (on a five star basis) then it should add the rating to the database to provide feedback on the quiz. 

- [x] As a user who has created a quiz in English, I want to translate it into another language (from a given list of options) so that multiple users can attempt my quiz.
* Given that I am a user who has created a quiz in English, when I choose the option to translate my quiz into another language (from the given list of options) then the questions and answers should appear in that language. 