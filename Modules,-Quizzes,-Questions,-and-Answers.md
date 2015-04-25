# Modules
To add a new module, simply create another line on in the mod_list.csv file within the /app directory. Remember that a header line is expected.  To add this new information to the database, enter your virtual environment in your terminal and enter:

`python manage.py refresh`

The only required field for an entry into the database is the module name.  However, in order to _use_ the module minimally, you must also include a `user_rank` and `level` names (which must already be in the database), and the `XP`, which specifies the experience gained from passing the module.

# Quizzes
To add a new quiz, you must create a line in the `quiz_list.csv` file within the /app directory. Remember that a header line is expected. The only _required_ field for an entry into the database is the quiz name.  However, to be able to use the quiz, you minimally must include the passing threshold (as a float-percentage, e.g. 0.9) and the module that the quiz is associated with.  To add this new information to the database, enter your virtual environment in your terminal and enter:

`python manage.py refresh`

(We are working to eliminate the following steps, but they are currently required.) To enable the quiz to be _rendered_, you must create a class for this quiz in `quizzes.py`. You will need to add two lines at the top of the quiz's class: 

`quiz = [name of quiz as string]`

`score = Score(quiz)`

This defines the name of the quiz, which is then passed to the `Score` class, which initializes variables required in the validation/assessment of the quiz and to check for a level-up.
Additionally you must add an entry to the `quiz_dict` dictionary within `quizzes.py`, where the key is the _quiz name_ in the database, and the value is the _class name_ in the python file.

# Questions

To add a new question, you must create a new line in the `question_list.csv` file in the `/app` directory.  Remember that a header line is expected.  The only _required_ information to enter a question into the database is the question_id.  However, to use this, minimally you must include the question text, the number of points the question is worth (in numerical form, i.e. 1, not 'one'), and the quiz that the question is associated with (in the future, you will need to specify the question type, i.e. either 'fitb' (fill in the blank), 'mc' (multiple choice), or 'tf' (true false), currently all questions are assumed to be 'fitb').  To add this new information to the database, enter your virtual environment in your terminal and enter:

`python manage.py refresh`

(We are working to eliminate the following steps, but they are currently required.)  To have the question actually _rendered_ within the quiz, return to `quizzes.py` and find the class that you have already created for your quiz.  Currently all questions are assumed to be fill in the blank, so you will only want to include a String Field, in the format below:

```StringField('Question Text?',
                            validators=[Required("Make sure to fill in this blank."),
                                        CorrectAnswer(al.query.filter_by(answer_id=ANSWER_ID).first().answer,QUESTION_ID)])```

where ANSWER_ID refers to the ID number (in numeral form, i.e. 1, not 'one') of the answer to the question, as it is stored in the database (discussed below), and QUESTION_ID refers to the ID number of the question specified by this particular StringField.  Also, be sure to include:

`SubmitField('Text that appears on submission button')`

in order for your quiz to be validated.

# Answers

To add a new answer, you must create a new line in the `answer_list.csv` file in the `/app` directory.  Remember that a header line is expected.  The only _required_ information to enter a question into the database is the answer_id.  However, to use this, minimally you must include the answer text and the question id (in the future, you will need to specify the truth value; this is so answers can be specified for multiple choice questions - and identified as correct or incorrect options).  To add this new information to the database, enter your virtual environment in your terminal and enter:

`python manage.py refresh`

(We are working to eliminate the following steps, but they are currently required.)  As mentioned above, be sure to include (in the CorrectAnswer validation flag within the questions' StringField) the answer_id for the specific question.  There are no additional steps required for answers to be accessed.