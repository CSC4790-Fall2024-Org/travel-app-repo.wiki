# Release 3 Artifacts

## A full working path through the application is expected. The shallow trench must be functional.

## Test Scenarios 
A listing of scenarios that are being used to manually test the application,
with indications of which ones are passing/failing. Organize the pass/fail results by date tests
were run. Strive to execute the tests at least once per sprint. Use a table on your Wiki to
present this info. Automated unit tests may be used in lieu of manual tests, but manual ones
are sufficient.

## Alpha Test results 
– Engage with several stakeholders/users who will serve as alpha testers for
the application. Ask them to use the application and provide feedback. Submit a thorough
report on your wiki that details
  - who the alpha testers were and how much time they spent testing the app
  - what the testers discovered, i.e., their feedback on the app, including problems and
    suggestions
  - how you will address their feedback for the Final Release


## Alpha Testers

### Test Perspective of someone who is abroad

What they liked? 

Obstacles/unhappy paths ran  into:

Suggestions for improvement: 

### Test Perspective of someone who previously went abroad

What they liked? 

Obstacles/unhappy paths ran  into:

Suggestions for improvement: 

### Test Perspective of someone who is going abroad in the future

What they liked? 

Obstacles/unhappy paths ran  into:

Suggestions for improvement: 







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



## Install:

- //npm install react-native-picker-select
- //npm install react-native-sectioned-multi-select
- //npm install react-native-vector-icons 
- npm install react-native-dropdown-picker
- npm install react-native-keyboard-aware-scroll-view


Updating the expo SDK
https://docs.expo.dev/workflow/upgrading-expo-sdk-walkthrough/
run these two commands in studyguide in your vscode terminal

npm install expo@latest

npx expo install --fix


