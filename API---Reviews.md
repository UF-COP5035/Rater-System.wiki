# Reviews
* /reviews - Get a list of all reviews
* /reviews - Create a review

 Parameter   | Type          | Required
------------ | ------------- | ------------
student_id | string | true
teacher_id | string  | true
course_id | string  | true
review_content | string  | false
           
* /reviews/:id - Get single review by id
* /reviews/:id - Update a review

 Parameter   | Type          | Required
------------ | ------------- | ------------
student_id | string | true
teacher_id | string  | true
course_id | string  | true
review_content | string  | false

* /reviews/:id - Delete a review