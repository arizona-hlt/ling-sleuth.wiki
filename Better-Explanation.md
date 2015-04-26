You click on the learn/modules page.  Choose a module by clicking on it - which takes you to the modules page.

_In views.py, this loads the modules function_  This uses the quiz_dict with the module name, which references the quiz class and creates an instance of it.  Assuming the method is GET and not POST, the module page is rendered, with the specific module content and the quiz form._

_Each quiz has its own class in the `quizzes.py` script.  These classes each contain a field specifying each question, plus a field for the submit button which validates the form (i.e. each field in the class) based on each field's validators.  Each field has two validators, one that requires that the field be filled (i.e. the question answered by the user), and one that checks for the correct answer._  

_This latter validator, CorrectAnswer, is a custom validator - it is a separate class within the `quizzes.py` file.  It requires two arguments: the first, is the actual answer to the question (when we begin using multiple choice questions, we'll need to add an extra query statement to pick the true answer) which is determined by querying the answer_id, and the ID of the question.  Currently these IDs have to be hard-coded into the argument - eventually, this should be automatic.  The CorrectAnswer class checks the true answer with the submitted answer, and if there is no match between them, a ValidationError is raised, and the question ID and the question's points are sent back._

_There is another separate 'special' class called 'Score'.  This class calls the database and stores several quiz-specific values that can be accessed during Validation._

_Back in `views.py`, once the method has changed to POST, a check is performed to see if the quiz was "aced" or not.  (N.B - this validation can and should be placed in a separate `validate_quiz.py` script to keep `views.py` clean)._