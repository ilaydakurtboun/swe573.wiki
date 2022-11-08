This page contains requirements that can be functional, non-functional, user etc, user scenarios and elicitation questions.

# Terminology
* **Software**: In this documentation, software means that the project system.
* **Post**: In this documentation, post is a combination of link, media, text and platform that the content is coming from.
* **Space**: In this documentation, space is a general topic that might be related a lot of special topic and that might have posts in it.

# Requirements
* When the user clicks "Register", the software should open the form of “Register”.
* If the user wants to create an account with existing email, the software shall give the existing account error.
* If the user's passwords do not match each other in Register Form, the software shall give the do not matching passwords error.
* When the user clicks "Login", the software should open the form of “Login”.
* If the user wants to login with nonexisting email, the software shall give the nonexiting account email.
* If the user enters a wrong password, the software should give incorrect credentials error.
* When the user registers, the software should redirect the user to login page.
* When the user logs in, the software shall redirect the user to main page.
* When the user clicks the "Spaces" tab, the software shall show the recent topics for posts.
* When the user clicks a topic from Spaces screen, the software shall show the topic-related posts.
* When the user wants to create a new space, the software shall save the space that user creates.
* When the user wants to add a post to a space, the software shall save the post in that space.
* When the user clicks the "Recent Post" tab, the software shall show the recent posts from any space.
* When the user wants likes a post and clicks the "Like "button, the software shall add the post to "Your List" section.
* When the user wants to add some comment on a post and clicks the button “Comment”,the software shall save his comment.
* When the user clicks "Your List" tab, the software shall show the liked posts.
* When the user clicks "Your Posts" tab, the software shall show the his posts.
* When the user wants to create a post, the software shall get the input from user.
* When the user clicks "Private" in create post section, the software shall makes the post visible only the owner user.
* When the user clicks "Browse Media" button, the software shall open the browse media screen.
* When the user adds a link, the software shall makes it url.
* When the user adds a label in create post section, the software shall assign the post to the label. 
* When the user clicks the button “Submit” in create post section, the software shall create a new post.	
* When the user wants to find a word related posts and writes the word to search bar, the software shall show the related results.
* When the user wants to add non-existent label to a post, the software shall makes the create label available.
* The system should accept requests.
* The backup of database is recreated for 3 times of a month. 
* The response time of the API requests should not exceed 10 seconds.
* The registration of the platform should be verified by email verification.
* Email or phone number that used for registration should be unique.

# User Scenarios
### Scenario - 1
The first persona is Ilayda. She is a software engineering student at Boğaziçi University. She wants to follow up the trend topics in Sofware Engineering Tools. However, she does not have much time to scroll through different social media platforms because of her job and homeworks.
1. Ilayda logs in the SWE573 application.
2. Ilayda scrolls the spaces screen, and finds software-related topic.
3. Ilayda clicks the topic, and see the all related posts.
4. Ilayda clicks the like button.
5. Ilayda clicks the your list section, and see the all posts that she liked.
### Scenario – 2
The second persona is Ilyada. She is unemployed. She has much time to scroll through different social media platforms. Therefore, she wants to spend her time to some good things within the social media. She wants to share posts that her saw in one place to keep them as a group. 
1. Ilayda logs in the SWE573 application.
2. Ilayda clicks the spaces screen, and creates a new space economic topic.
3. Ilayda shares the posts from different social media platforms into this space.

# Elicitation Questions
1.	Which platforms should be supported by this application?
2.	How user modify his post?
3.	Are there visual changes such as font, size, colour changes?
4.	Which register methods be available?
5.	How should system behave when a user wants to share a post from another application?
6.	Is there full integration or is there quote format?
7.	Is there liking mechanism?
8.	Is there recommendation mechanism?
9.	Is there grouping mechanism?
10.	Is there report mechanism?
