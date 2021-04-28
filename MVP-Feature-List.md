### MVP List
Medium-Difficulty, a Medium clone, is a website for users to share, create stories, comment on stories, follow stories, get feeds on stories, bookmark stories, view topics and categories.

Features to be implemented:
### 1. New account creation, log in, log out, and guest/demo login
* Sign up redirects user to the sign up page.
* Log in redirects user to their unique user page.
* Log out redirects user to root/splash page.
* All readers(logged in USERS and temporary VISITORS) can read stories.

* Once logged in:
  * Users can follow a category.
  * Users can view feed.
  * Users can like stories.
  * Users can comment on stories
  * Users can create stories.
  * Users can read stories.
  * Users can edit their stories.
  * Users can delete their stories.

### 2. Create stories
* If logged in, clicking personal story leads to users story page.
* If not logged in, redirect visitor to sign up/ login page
* Create story redirects to create story page.

* Create story page allows user to:
  * Create(write)story 
  * Use tags to categorize article 
  * Publish(redirects user to story page) 'purgatory page'.

* Story page allows user(owner) to:
  * Edit story
  * Delete story
  * Save 
  * Publish

* Stories will have a user(owner).
* Stories will have category tags.
* Published stories will have unique URL.

### 3.Like stories
* Liking a story does not redirect.
  * Only available to logged in users.

* Liking a story adds to unique like counter.
* Liking an already liked story removes a users like.
* Stories have a like counter.
* Users can like any story.
* When a user likes a story, it is public (users are displayed).
* Likes sorted chronologically.

### 4. Follow AUTHORS

* USERS are linked to stories they authored.
* USER page has a follow author button.
* Following an AUTHOR populates their stories on USER's feed.
* USERS can follow AUTHORS.
* If visitors try to follow author, redirect to user signup.

*Authors can see how many users follow them, and the identities of those users.



### 5. Shows feeds
* Feed is populated by number of likes, number of comments. 
  * Population pulled from followed AUTHORS and followed topics.
    * Followed Authors
    * Followed Topics (single or multiple)
* Feeds can be sorted by:
 * Popularity (Likes, comments, views)
    * Views are determined by user story access.
  * Trending (recently published stories)

### 6. Comments
*  Clicking comment button opens comment sidebar.
  * Sidebar contains all comments on a story, comment input form.
*  USERS can see, make, edit, and delete personally owned comments.
*  Visitors can see  comments.
  * If visitors try to submit comment, redirect to user signup.


### 7. BONUS Bookmarks stories
* Button saves stories to a bookmark pages
### 8. BONUS
* Topics are linked to stories.
* Topics can have recommended users (high occurrence of topics in user stories).
* Topics are unique.
* Topics are listed by user once written by user.