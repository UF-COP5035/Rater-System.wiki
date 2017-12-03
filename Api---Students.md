# Students
* /students - Get a list of all students
* /students - Create a student

 Parameter   | Type          | Required
------------ | ------------- | ------------
username | string | true
fullname | string  | true
course_ids | string  | false
review_ids | string  | false
           
* /students/:id - Get single student by id
* /students/:id - Update a student

 Parameter   | Type          | Required
------------ | ------------- | ------------
username | string | true
fullname | string  | true
course_ids | string  | false
review_ids | string  | false

* /students/:id - Delete a student
* /students/:username/user - Get single student by username
* /students/:student_id/courses - Get full list of courses by student
* /students/:student_id/reviews - Get full list of reviews by student
* /students/:student_id/teachers - Get full list of teachers by student