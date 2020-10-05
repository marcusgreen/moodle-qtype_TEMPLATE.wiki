When making a new question type you will need to understand how the Moodle Question Engine works. This page (and particularly the diagram) may help
https://docs.moodle.org/dev/Question_Engine_2:Design

read this page

https://docs.moodle.org/dev/Question_types

Here is my diagram of the quiz tables from Moodle 3.5
https://www.examulator.com/er/3.5/components/quiz.html

This is from Moodle 3.8 but the underlying structure has not changed significantly between those two.
https://examulator.com/er/3.8/question_bank/

And you can explore more recent version with additional detail starting here
https://www.examulator.com/er/output/tables/quiz.html
(Note the link to the ER diagrams at the top)

Tim Hunt is the Moodle quiz maintainer, but if you have a question you think he might be able answer, ask it as a general question in the forums and read through his previous postings first. There are very few imaginable questions about Moodle question types and quizzing he has not answered already.

### General advice
Create phpunit tests. Apart from testing changes to your code it will document the expected behaviour, both for the future you and other developers. 
Include some example questions in xml format. XML format will preserve all content so it makes it easy to test the inclusion of images etc.
https://docs.moodle.org/en/Export_questions

### Things to check/test

* Check your question will work if there is more than one per page. 
* Check if it works with other question engine based activities, e.g. StudentQuiz. https://moodle.org/plugins/mod_studentquiz

* Does it work with the Mobile app?
* Does it work with core themes and popular 3rd party themes
* Does it work with the most popular web browsers?
* If the question type processes text will it work with non ascii (e.g. Cyrillic)
* Does backup/restore work as expected.
* Are images saved and restored on backup (e.g. in text areas)
