# Administrators
* `/administrators` - Get a list of all administrators
* `/administrators` - Create a administrator

 Parameter   | Type          | Required
------------ | ------------- | ------------
`username` | string | true
`fullname` | string  | true
`teacher_ids` | string  | false
           
* `/administrators/:id` - Get single administrator by id
* `/administrators/:id` - Update a administrator

 Parameter   | Type          | Required
------------ | ------------- | ------------
`username` | string | true
`fullname` | string  | true
`teacher_ids` | string  | false

* `/administrators/:id` - Delete a administrator
* `/administrators/:username/user` - Get single administrator by username
* `/administrators/:administrator_id/courses` - Get full list of courses by administrator
* `/administrators/:administrator_id/reviews` - Get full list of reviews by administrator
* `/administrators/:administrator_id/students` - Get full list of students by administrator
* `/administrators/:administrator_id/teachers` - Get full list of teachers by administrator