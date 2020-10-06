Assuming your new question type is called category 
From the command line in the folder

moodle/question/type

Create an instance of the template with 

git clone https://github.com/marcusgreen/moodle-qtype_TEMPLATE category

rename the file 
lang\en\qtype_YOURQTYPENAME.php 
to
lang\en\qtype_category.php 

Search through that file and replace all occurrences of YOURQTYPENAME with category

rename the file
edit_YOURQTYPENAME_form.php 
to
edit_category_form.php 






