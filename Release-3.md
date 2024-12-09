# Release 3 Artifacts

## A full working path through the application is expected. The shallow trench must be functional.

## Test Scenarios 
A listing of scenarios that are being used to manually test the application,
with indications of which ones are passing/failing. Organize the pass/fail results by date tests
were run. Strive to execute the tests at least once per sprint. Use a table on your Wiki to
present this info. Automated unit tests may be used in lieu of manual tests, but manual ones
are sufficient.

| Date | Sprint | Test | Result | Feedback |
| ------------- | ------------- |------------- | ------------- | ------------- |
| 10/25 | 8 | Being able to sign up and getting verified for a edu email | passed | only able to sign up with edu email and it sent a verification email |
| 11/01 | 9 | Being able to see posts by location | passed | you can access the posts by location |
| 11/06  | 10 | * Creating posts and displaying posts with all the necessary features (user, post info, location) | failed | the information was posted correctly, but the user and location is showing as id instead of the actual word |
| 11/13 | 11 | * Trying to sign up and create posts to simulate what a user would do (before doing the alpha test) | failed | buttons not working due to new expo architecture | 
| 11/17  | 11 | * Creating posts and displaying posts with all the necessary features (user, post info, location) | passed | all of the information is correctly displayed including location and user in view posts page |
| 11/17  | 11 | * Trying to sign up and create posts to simulate what a user would do | passed | buttons were fixed |
 
\* Test Scenarios that initially failed but were later fixed

## Alpha Test results 
– Engage with several stakeholders/users who will serve as alpha testers for
the application. Ask them to use the application and provide feedback. Submit a thorough
report on your wiki that details
  - who the alpha testers were and how much time they spent testing the app
  - what the testers discovered, i.e., their feedback on the app, including problems and
    suggestions
  - how you will address their feedback for the Final Release


## Alpha Testers
Aphrodite Dimopolous (went abroad), Tana Benitez, Quinn Johnston, Kristina Copper, Maddie Guilliano (currently abroad)

### Test Perspective of someone who is abroad

What they liked? 
- Only available to verified university students
- Simple sign up/login
- Ability to view posts by location and/or expense range
- Inclusion of dietary restrictions (one of our testers has dietary restrictions so they really enjoyed this feature)
- Inclusion of specific programs and multiple cities per country 

Obstacles/unhappy paths ran into:
- View posters university 
- Ability to view posters age and specific program

Suggestions for improvement: 
- Potential inclusion of coupons or discounts specifically for students 
- More CSS and design changes 

### Test Perspective of someone who previously went abroad

What they liked? 
- Emails verified for users and programs were specific for Villanova students 
- Many filters

Obstacles/unhappy paths ran into:
- Preferred automatic sign in 
- Ability to view a posters university  

Suggestions for improvement: 

### Test Perspective of someone who is going abroad in the future

What they liked? 
- Enjoyed the program specification 
- Ability to leave a description
- Ability to comment 

Obstacles/unhappy paths ran  into:
- Notifications for user when another user comments
- Ability to views a posters age (for countries with stricter age requirements)

Suggestions for improvement: 
- Ability to view posts by most recent or being able to see when the post was posted
- Ability to view someones major
- Ability to view the specific program (if they had an internship)


## Presentation Feedback:
- look into ability for users to include pictures as part of their post


# Release 3 notes

### Sprint 8 
Correct email verification (8) - Ella

Dropdowns for signup page (5) - Erica

Ability to create a post and get it added to firebase (8) - Isa 

Find post page (8) - Madison

### Sprint 9
TO DO
- Add ability to select multiple options in food posts fields (restaurant can be both for lunch and dinner)
- Add filters (location, name, time, type, expense, dietary restrictions, num stars, description), some are text box some select and some multi select
   - multi select: https://www.npmjs.com/package/react-native-sectioned-multi-select
- fix sizing on sign up page - currently distorted/shrunk

Sprint 9 Buddy team demo notes (from Buddy team testing our app)
- make year feature more clear - year studied/studying abroad
- don't let the user accidentally post twice, change the navigation 
- expo go screen blinking/shaky while signing up 
- issue with description not showing, need to display attribute 

### Sprint 10
TO DO 
- Erica working on CSS
- Persistent login/maintaining user id throughout all of app after login (ella), also get this to be added to firebase when a post is made 
- Updating the filters and dropdowns for make post and view post

new tasks for sprint 10
- Schedule alpha testers, have 2 people (one who went abroad and one who is going)
- Run test scenarios each sprint
Clarify what this means and ask how to document in class on 11/11

### Sprint 11
- make address and link to website be conditional, only show if added
- user id make say the user name
- add dietary restrictions here
- also add stars
- generally fix the page navigation


## Demo

https://github.com/user-attachments/assets/8cd30cf4-6ab2-4f70-8267-e8413dba9b73



https://github.com/user-attachments/assets/97592d49-34a9-4e92-9ac6-7f03c8383854




## Install:

- npm install react-native-dropdown-picker


Updating the expo SDK
https://docs.expo.dev/workflow/upgrading-expo-sdk-walkthrough/
run these two commands in studyguide in your vscode terminal

npm install expo@latest

npx expo install --fix


