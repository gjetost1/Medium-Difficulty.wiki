# `/Login`
  ### Log in Page
  ######   This page will display a form where an existing user can log in, allowing them to access their personal page and information. Logging in allows users full access to Medium Difficulty, including following, likes, and comments.
    * `GET /login`
    * `POST /login`

# `/Signup`
  ### Sign up Page
  ###### This page will display a form where a new user can sign in. User can input their personal info into the fields, which will fill out the information on their user page.
   * `GET /signup`
   * `POST /signup`

# `/`
  ### Home Page
  ###### This page will display the splash page, including a feed. The feed will display 6 top most recommended topics, 6 trending topics, 2 recommended topics and infinite scroll showing more topics. The home page includes a button to create a story, links to access user pages
   * `GET /home`

# `/User/:id`
  ### User Page
  ###### This page will display a user's personal page, including followers displayed in number and ordered by most recent. A user can only modify their own page. Visiting an un-owned user page will display basic info on a user, as well as any stories that they've written, ordered by most recent.
   * `GET /user`
   * `POST /user/:id/follow`
   * `DELETE /user/:id/follow`

# `/Story/:id`
  ### Story Page
  ###### This page will display the story page, including author name and story content. All users will be able to see likes displayed in numbers and likes ordered by most recent liker, comments and ordered by first-most commenter to last commenter. Logged-in users will be able to see and edit their own comments and likes. Authors are able to edit their owned story details from this page.

   * `GET /story/:id`
   * `PUT /story/:id`
   * `DELETE /story/:id`
   * `POST /story/:id/comment/`
   * `DELETE /story/:id/comment/:id`
   * `POST /story/:id/likes/`
   * `DELETE /story/:id/likes/:id`

# `/Create-story`
  ### Create Story Page
  ###### This page will allow a logged-in user to create a story and publish it. Logged in user will input story title, story content, and accompanying image url, which will be available to other users when published. 
   * `GET /create-story`
   * `POST /create-story`

BONUS
# `/Categories`
  ### Categories Page
  ###### This page will display the categories page, split up by topics. Logged in users can click on topics to add them to followed topics, which will determine how a user's feed is populated. 
   * `GET /categories`




  


