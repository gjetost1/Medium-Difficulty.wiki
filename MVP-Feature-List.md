### MVP List
Medium-Difficulty, a Medium clone, is a website for users to share, create stories, comment on stories, follow stories, get feeds on stories.

Features to be implemented:
### 1. New account creation, log in, log out, and demo login.
* Sign up redirects user to the sign up page.
* Log in redirects user to their user page with authorized permissions.
  * Logged-in users can create, edit, and delete stories.
* Log out redirects user to home page.
* All visitors can read stories.

* Once logged in:
  * Users can view feed.
  * Users can like stories.
  * Users can comment on stories
  * Users can create stories.
  * Users can read stories.
  * Users can edit their stories.
  * Users can delete their stories.
  * Users can follow and unfollow other users.

### 2. Create stories
* If logged in, clicking personal story leads to users story page.
* Create story redirects to create story page.

* Create story page allows user to:
  * Create (write) story 
  * Publish (redirects user to story page).

* Story page allows user(owner) to:
  * Edit story
  * Delete story
  * Publish story

* Stories will have a user(owner).
* Published stories will have unique URL.

### 3. Like stories
* Liking a story does not redirect.
  * Only available to logged in users.

* Liking a story adds to unique like counter.
* Users can unlike a story by clicking unlike.
* Stories have a like counter.
* Users can like any story.


### 4. Follow AUTHORS

* USERS are linked to stories they authored.
* STORY page has a follow author button.
* Following an AUTHOR populates their stories on USER's feed.
* USERS can follow AUTHORS via Story page and Search function.
* Via the User Page, Authors can see how many users follow them, and the identities of those users.
* Users can see how many followers another User has via User Page and Search function.

### 5. Shows feeds
* Feed is populated by authors a user follows. 
  * Population pulled from followed AUTHORS stories.
* Feed is sorted by date a story was published.  

### 6. Comments
*  Logged in users can comment on stories.
*  Comments create comment bars under a story.
  * Comments are sorted from oldest to newest.
*  USERS can see, make, and delete personally owned comments.


### 7. BONUS Views
*  Every time a story page is visited, it increments a views counter.
*  Views can be seen on a story on the home page.
*  Views can be seen on a story on a user's profile.

### 8. BONUS Search
* Search is case-insensitive
* Users can search for other users by username.
* Users are sorted by date created, from oldest to newest.

# NOT IMPLEMENTED
### 7. BONUS Bookmarks stories
* Button saves stories to a bookmark pages
### 8. BONUS
* Topics are linked to stories.
* Topics can have recommended users (high occurrence of topics in user stories).
* Topics are unique.
* Topics are listed by user once written by user.