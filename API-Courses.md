# Courses
* `/courses` - Get a list of all courses
* `/courses` - Create a course

 Parameter   | Type          | Required
------------ | ------------- | ------------
`course_name` | string | true
`course_code` | string  | true

           
* `/courses/:id` - Get single course by id
* `/courses/:id` - Update a course

 Parameter   | Type          | Required
------------ | ------------- | ------------
`course_name` | string | true
`course_code` | string  | true

* `/courses/:id` - Delete a course
* `/courses/:course_id/students` - Get full list of students by course