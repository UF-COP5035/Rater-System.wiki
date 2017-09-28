# Welcome to the Gator-Grader wiki!

## Tasks completed
### Initial Project Set up
- We have determine the project we will be completing is a clone of the UF grading system Gator Rater.  We will recreate the current features, only to be applied to high school students.  Once this has been completed we will move on to implement some new features outside of the current features of Gator Rater.
- The project framework has been scaffolded using Angular 4.  In addition, we will be using Node.js and MongoDB as other technologies.  Two mongo instances have been created (one for development and one for master) to allow for remote access to databases.
- We have integrated Travis CI into our Github repository.  This will allow for every build to be tested prior to it being merged into our branch.  In addition, we are using a two branch system, dev and master.  We will be making all pull requests from our personal local forks to the main repository's dev branch.  From there the code will be reviewed and once approved merged into dev.  Only after the completion of significant tasks (which are broken into subtasks) have been completed and successfully merged, will a Pull Request be opened from dev to master.
- Deployment has been set up as well via Heroku.  This is configured so that once an approved Pull Request to master has been merged, the web app is deployed via Heroku to the URL: [here](https://gator-grade.herokuapp.com/).  This is a live production deployment and therefore will always be maintained as an active site.
### Initial Project Framework
- Gator Grader will have three users: 
* Student
*  Teacher
*  Admin
*  **Currently Student and Teacher components are implemented**

**Current Pages:**
*  Welcome Page
*  Survey Page 
    
## Tasks in progress
- We are currently working on finishing the survey page for students. Each Teacher will be broken out in their own tab and students will be able to fill out multiple surveys at once. 
- The Admin role will be created to sort through student responses and export into csv format.   

## Tasks still open
- Creation of data models in collection on MongoDB.  This will include the routes to the access the data as well
- Login Stuff