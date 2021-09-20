***Replace default README File***
**User Story**
As a Project Manager, I want to see a completed Readme file so that I can understand more about your project. 
**Acceptance Criteria**
- [ ] Readme located at the root of your project has been updated with info from the wiki.  
See https://github.com/adamLovettApps/JamOut/blob/main/README.md for an example. 



***Replace default favicon File***
**User Story**
As a Project Manager, I want to see an updated favicon so that I can easily identify your application in a list of tabs. 
**Acceptance Criteria**
- [ ] Favicon has been updated from the default icon provided by the project starter. See https://www.favicon-generator.org/ for a simple favicon generator 



***Deploy for the first time***
**User Story**
As a Developer, I want to deploy my starter app to Heroku so that I can make sure I can deploy changes consistently. 
**Acceptance Criteria**
- [ ] The cloned starter app has been deployed to Heroku.



***Create About Links on the Home Page***
**User Story**
As a Developer, I want to display links to my GitHub and LinkedIn profiles so that prospective hiring managers can learn more about me after looking at my project. 
**Acceptance Criteria**
- [ ] Links to your LinkedIn and GitHub profiles should appear on the homepage of your application 



***Sign Up Functionality***
**User Story**
As a User, I want to create an account so I can use the website. 
**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Sign Up (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a sign up form.
- [ ] After filling out the form and clicking a Submit button an account is created. 
- [ ] A message is displayed to the user indicating that the account has been created. (optional)
- [ ] The user is redirected to an appropriate page (determined by the developer)
- [ ] The user has some indication that the user is now logged in. 



***Login Functionality***
**User Story**
As a User, I want to login with my previously created account so I can use the website. 
**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log In (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a login form. 
- [ ] After filling out the form with username and password and clicking a Login button the user is logged in.  
- [ ] A message is displayed to the user indicating that the user has successfully logged in (optional) 
- [ ] The user is redirected to an appropriate page (determined by the developer)
- [ ] The user can visually identify they’ve been logged in by having their username displayed in the navigation bar. 



***Error handling Complete***
**User Story**
As a Developer, I want to validate the LogIn/Signup forms being submitted so my users have a good experience when using my application. 
**Acceptance Criteria**
- [ ] (Log In) If the username/password combination is wrong, or the user does not exist the login fails. 
- [ ] (Log In) A message is displayed to the end user indicating which fields are invalid. 
- [ ] (Sign Up) If the username/email already exists, the signup form fails
- [ ] (Sign Up) A message is displayed to the end user indicating which fields are invalid. 



***Logout Functionality Complete***
**User Story**
As a Logged In User, I can log out of my account so I can ensure it isn’t used without my permission. 
**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log Out (only when logged in)
- [ ] When clicking this button/link the session ends and the user is logged out. 
- [ ] When refreshing the page or traveling to other pages the user does not appear to be logged in 
- [ ] The logged out user can log in with a separate account without issue. 


***Demo Login Functionality Complete***
**User Story**
As a Project Manager, I can use a Demo Account so that I can use the application without having to use the signup form.  
**Acceptance Criteria**
- [ ] A link/button appears in the navigation form and/or Login Form titled “Demo Login”  (only when logged out)
- [ ] When clicking this button/link the user is automatically logged in as a Demo User (a previously created account for testing) without the need to fill out the signup/login form. 
- [ ] The user is redirected as if they successfully completed the Log In form.



***Auth Styling Complete***
**User Story**
As a User, I would like to see at least basic styling on the signup and login forms so that the application doesn’t appear too similarly to the default application provided. 
**NOTE**: Specific style choices are up to you. But use common sense given your time, ability and wireframes. 
**Acceptance Criteria**
- [ ] Sign up and Login forms have been styled appropriately. 

***Mobile Responsiveness***
**User Story**
As a User, I would like to comfortably use the application with appropriate styling and responsiveness on my phone without hiccups or css bugs. 
- [ ] Media Queries and Google Dev tools to cycle through different looks.

***Updating Profile Picture***
**User Story**
As a User I would like to click on a circular placeholder photo icon to change my profile picture so I know that is where and how I can change my profile image. 
**Acceptance Criteria**
- [ ] Upon sign of new account an "profile anon" icon to indicate the ability to change that photo 
- [ ] Photo will be circular in convention and clicking on that circle will open up an AWS file upload. 

***Updating Sun Sign***
**User Story**
As a User I would like to update my user profile to Sun sign,
**Acceptance Criteria**
- [ ] Upon sign of new account an user will have the option to calculate their signs and apply it their accounts.  
- [ ] If I needed to I can recalculate my sun sign and have that new sign applied to my profile 

***User's List of Signs***
**User Story**
As a User I would like to add to, update, and delete rows in my list of signs. I should be able to access all my existing friends as options on a drop down/Search options on my chart. If I add a second user, I should be able to add calculate the compatibility between that user and myself(or another user).
**Acceptance Criteria**
- [ ] I navigate to a page of my current saved signs 
- [ ] i have the option to add a row to my table of signs
- [ ] i have the option to add a name, calculate a sun sign and , save that calculation as a row in my chart 
- [ ] I have the ability to use my existing friend or myself as inputs in my chart to be saved as a row 
- [ ] I have the ability to add a second user to the list row to calculate a compatibility rating 
- [ ] I have the option to read more about that specific compatibility with a short modal pop out with text about that specific pairing 
- [ ] i can delete the secondary user from my row and only have a single user and their sun sign information 
- [ ] i can delete an entire row removing all information 

***Friend Request/Pending Request/Friends List***
**User Story**
As a User I would to send friend requests as well as receive pending request to approve or decline so I don't receive any unwanted friends. 
**Acceptance Criteria**
- [ ] I have the ability to add prospective friends a friends request
- [ ] That user would receive that request and choose to accept or decline that request 
- [ ] If accepted, I will see my pending request disappear on for both users and see my new friend added to my friends list  
- [ ] If declined, I will see my pending request disappear on for both users



***Daily Horoscope***
**User Story**
As a User I would get a daily horoscope that pertains to my sun sign. 
**Acceptance Criteria**
- [ ] upon logging in I would have access to my horoscope on my user profile. 
- [ ] within the area presenting the horoscope with contain a button that redirects you to the horoscope feed to make a post with daily horoscope



***Horoscope Feed***
**User Story**
As a User I can post , edit, and delete my posts on the horoscope feed.
**Acceptance Criteria**
- [ ] with an existing daily horoscope i can add additional content to my horoscope and post it to the feed 
- [ ] i have the ability to edit my specific post content on the feed.
- [ ] i have the ability to delete my horoscope post from the horoscope feed



***Daily Tarot BONUS***
**User Story**
As a User I would get a daily tarot card with a small des. 
**Acceptance Criteria**
- [ ] upon logging in I would have access to my horoscope on my user profile. 
- [ ] within the area presenting the horoscope with contain a button that redirects you to the horoscope feed to make a post with daily horoscope
