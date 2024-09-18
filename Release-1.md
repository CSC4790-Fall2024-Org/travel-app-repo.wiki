# Notes on Scope 

We will use countries Villanova students go to during study abroad as country options since we are starting by limiting app’s scope to focusing on Villanova students 

For the shallow trench, we will start with just recommendations for food, then expand to recommendations of places to stay (hotels, hostels, etc.) and things to do (museums, clubs, etc.) 

By nature of our app, our intended users are limited to university students going to study abroad 

To start, we are not going to have the feature for commenting on recommendations, so people will just make a new recommendation if they want to talk about a place someone has already posted about. 


# 360 Perspectives
1. Student Going Abroad: A student going abroad does not know the local places to go to eat, visit, and stay because they are going to be living and attending school in a place they are not from. When looking for recommendations, a student going abroad does not have many resources to find recommendations for a few reasons. Since students are typically going somewhere they have never been or they have been only on a vacation, they do not have friends to ask for recommendations initially. Furthermore, most resources cater towards tourists going abroad. However, a student’s budget is more limited than tourists. Also, a student is likely to want to go to places that the locals go to, not tourists, since students stay abroad for extended periods, like a semester. Moreoever, students prefer to get recommendations from other young adults because they are interested in going out and spending time with people around their ages. 

2. Student who Has Gone Abroad: A student who has been abroad has had the opportunity to explore another country, make friends with local students, and find their favorite spots to eat, stay, and go out. They would be the perfect person to make recommendations to students going abroad to the city where they traveled. Students who have been abroad enjoy talking about their experiences and will want to be able to share about where they went with other students. Also, students who have gone abroad were once students anticipating going abroad. A student who received recommendations from other students before going abroad will be inclined to continue being a part of the conversation by sharing recommendations after they go abroad. Students who have gone abroad and needed recommendations but did not have any because they did not have this app will want to help other students in their position. Therefore, they would want to share their recommendations, too, if they find out about the app after going abroad. 

3. Stakeholders (App Developers): The application developers want to facilitate students sharing recommendations about places to eat, things to do, and places to stay while studying abroad. The app developers would like users to be able to filter through their posts to see posts for the country they are visiting and for the type of recommendation (food, place to go out, place to stay) they are looking for at a minimum. Developers would also like to include more filters if there is time, such as cost or number of stars. However, the app would be usable for users with the minimum filters. Furthermore, the app developers would like to start by catering the app to specifically students at Villanova, with the option to expand to students at other schools in the future. App developers would like to use a tech stack that everyone on the team has some experience with, which influenced the choice to use React Native, Firebase, CSS, and JavaScript. Developers who went abroad know they were more inclined to travel around with their phone than their laptop while abroad, so they want the app to be for mobile devices. Therefore, React Native over React was chosen for the tech stack.  

4. Stakeholders (Program Directors): Directors of study abroad programs want students to feel comfortable going abroad so that they are more likely to participate in study abroad programs. They want students to have a positive experience. Therefore, they want students to know where to eat and stay that they can both afford and enjoy. Also, directors want students to be able to immerse themselves in the local culture and go out places that other young adults will be. Therefore, directors of study abroad programs want students to be able to share recommendations with each other. Since students may not have time to meet in person, especially if they are in different grades, directors want to have an application that allows students to share recommendations and experiences with each other without having to meet in person. Thus, an application is a perfect solution. 

# Competing Products
1. Airbnb, Vrbo: These are apps strictly dedicated to homestays. Any user, regardless of country or region, can find a home or apartment to rent for short- or long-term stays. While Airbnb and Vrbo are extremely popular and useful, they do not inform users about popular attractions or restaurant recommendations. They will inform the client how far a specific home/apartment is from a popular dining area or attraction; however, it fails to elaborate. Additionally, there is no restriction on the type of user.  

2. Yelp, Yahoo Answers, Reddit: This app is dedicated to user posts and comments, which is not completely unlike our app. However, only students can use our app. This way, all user information has been verified and is coming from people of the same age, in university.  

3. Kayak, Skyscanner, Hopper, Rome2Rio: These apps are designed as flight booking and navigation apps. To use, the user identifies their starting and end destinations along with dates. These apps will identify the fastest and cheapest routes for the user to take, give their inputs. There is no section in any of these apps that allows users to post or comment. 

4. StudentUniverse: StudentUniverse is remarkably similar to Kayak, Skyscanner, Hopper, and Rome2Rio, yet StudentUniverse offers discounts on travel deals, however it does not allow for user comments or posts.  

5. Meetup, SpottedbyLocals: These apps are designed to inform travelers of local events or cultural experiences in each city. They are used to help immerse a traveler into a new environment like any local. The main differences between StudyGuide and these apps are that our users are verified college students and the information on StudyGuide comes from these verified college students. These apps are incredibly useful; however they lack the ability to inform the user of the age demographic or atmosphere specifics of the activities.

6. Tiktok, Instagram: These are social media apps that are completely run by user content and media. This is like StudyGuide, however on Tiktok and Instagram users are verified based on many factors. None of these factors are university student verification. Additionally, the content on these apps is not all to inform, many times content is created as entertainment.    

# Feasibility
We think the shallow trench version of our app is feasible – we all have some experience with React Native with Expo Go as a supporting tool from our Platform Based Computing class as well as projects we have completed in other courses. We have used JavaScript in React Native and have done simple formatting/front end work with CSS.  

The more challenging aspect of our project will be creating and using the database. We plan to use Cloud Firestore database for this as we have researched that it is compatible with React Native and we have found good tutorials online on using Cloud Firestore to flexibly store and sync data. Isabel and Madison have some experience using Cloud Firestore in Platform Based Computing as well. We have also all taken the Databases course, so we have a strong understanding of relational databases. 

# Risk
1. Our app being too similar to existing apps  
    - Mitigation plan: We are going to focus only on a young audience and reduce our scope to become a resource for Villanova Study Abroad. 

2. Database being hard to handle 
    - Mitigation plan: We will do significant research to become familiar with Cloud Firestore so that we all feel comfortable working with it. Also, for the moment, we are not going to include a comment function for the app to reduce the risk of encountering issues in the database. 

3. Filters not working correctly/ challenges when grouping results 
    - Mitigation plan: The posts will mostly rely on selecting an option (ex: type of restaurant: sit down, fast food or 1, 2, 3, 4, 5 stars) to reduce the difficulty that we could encounter when grouping similar results for the filters to function correctly. The only written section will be the actual recommendation.  
    - We also have some concern that Cloud Firestore will struggle if our queries are too complex, so we need to keep our database organized well and avoid using an excess amount of filters 

4. Saving user’s profiles in the app after their first use 
    - Mitigation plan: To ensure that the user is able to have their profile logged in the app whenever they access it, we will do significant research to understand the process that we have to follow to make that happen.  

# Tech Stack
React Native (will use Expo Go), Javascript, CSS, Cloud Firestore database (Firebase)

# Modelstorm
The client end (user interface) will include JavaScript, CSS, and React Native. The client end will be connected to the server side which is connected to the database containing the user profile and user posts. The relational will be connected to the database and contain cloud Firestore. 
Tech stack: React Native, Expo Go, Javascript, CSS, Cloud Firestore 
[Senior Project.pdf](https://github.com/user-attachments/files/16910040/Senior.Project.pdf)

# Feedback from Presentation
- Include comments and interaction between users as a future function 
- Include relevant filters for food (ex: dietary restrictions)
- Include information of local grocery shops 

# Retrospective 
- What went well: Time management, communicating properly, consistent with our progress, how we prioritized longer or more important tasks 
- What can be improved: dividing work evenly and based on strengths, becoming more comfortable with GitHub individually and using it as a group
