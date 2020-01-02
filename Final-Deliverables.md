# List Of Deliverables
| Team | Deliverables |   
|  :-: | :--------|
|Android| - Register Page <br>- Login Page <br>- Language selection page <br>- Proficiency exam page <br>- Exam result page  <br>- Profil page  <br>- Viewing someone else's profile <br>- Sending message request to other users <br>- Chats list page  <br>- Messaging page <br>- User search <br>- Content search (semantic search)<br>- Exercise  types list page <br>- Solving exercise page in writing <br>-Solved writing exercises page <br>- Comment and rating page  <br>- Add exercise page <br>- Exercises with image <br>- Recommended reviewers page    |
|Frontend| - Register Page <br>- Login Page <br>- Language selection page <br>- Proficiency exam page <br>- Exam result page  <br>- Profil page  <br>- Viewing someone else's profile <br>- Sending message request to other users <br>- Chats list page  <br>- Messaging page <br>- User search <br>- Content search (semantic search)<br>- Exercise  types list page <br>- Solving exercise page in writing <br>-Solved writing exercises page <br>- Comment and rating page  <br>- Add exercise page <br>- Exercises with image <br>- Recommended reviewers page <br>- W3C Annotation model implementation for annotation of image and text based essays. <br>- Unit tests!  |
|Backend| - Register Endpoint <br>- Login Endpoint <br>- Language endpoint <br>- Proficiency exam endpoint <br>- Grade endpoints  <br>- Profil Info endpoint  <br>- Chat Invitation endpoints <br>- Chats list endpoint  <br>- Messaging endpoints <br>- User search endpoint <br>- Content search (semantic search) endpoint <br>- Solving exercise endpoint <br>- Tagging endpoint <br>- Conversation endpoint <br>- Annotation endpoints <br>- Assignment endpoints <br>- Comment endpoints <br>- Content endpoints <br>- Essay endpoints <br>- Image and Sound File adding endpoints <br>- Rating endpoints <br>- Recommendation endpoints <br>- Essay review Request endpoints |
 
# Status and Evaluation of Deliverables
## Android
We have implemented register, login, language selection, proficiency exam, exam result pages, profile page, viewing someone else's profile, sending message request to other users, chat list page, chat page, user and content search pages, list of exercise types page, exercise solving page in the previous milestone and made an evaluation for these pages. 

#### Exercise solving page in writing
Users can write an essay in text format or upload a photo for the corresponding question. Both text and photos can be uploaded to support the requirement item 1.2.5.1. This page is also a part of the implementation of the requirement 1.2.2.4. except for tags part. 

#### Solved writing exercises page
Users can see their own solved writing exercises under the _Previously Solved Exercises_ heading in this page as stated in the requirement item 1.1.1.1.2.6. Also they can reach recommended users page and see ongoing reviews on this page. 

#### Comment and rating page
Users can search other users by clicking the search icon on the navigation bar. Users can click on the result and go to that user's profile page. In this page, the user can see another user's profile with his/her language, level and rate. User can also see two buttons on this page. One of them is to send message to that user. The second one is to rate him and write a comment, also user can see rates and comments previously made. In the comment and rating page, the stars looks great. This page is also a part of the implementation of the requirement 1.2.6.1. However, all users of this app can rate and comment each other. It would be better if this was possible only when the users have interaction with each other.

#### Add exercise page
Users can add exercises by clicking on the plus icon in the exercise type list page. Users need to write a question body and options and select the question level. They can add a photo. This implementation is the part of requirement item 1.1.1.1.2.7. 

#### Exercises with image
Previously in this app, photos were not displayed in the exercises. Displaying images in exercises improved our app. 

#### Recommended reviewers page
Users can list the recommended reviewers by clicking on the _recommended reviewers_ button on the previously solved writing exercises page. Users can see the first five reviewers here. These reviewers are displayed according to the response of API. This response logic returns the users who have the highest ratings _and_ whose level is higher than the review requester. 