# `/Login`
  ### Log in Page
  ######   This page will display a form where an existing user can log in.
    * `GET /login`
    * `POST /login`

# `/Signup`
  ### Sign up Page
  ###### This page will display a form where a new user can sign in.
   * `GET /signup`
   * `POST /signup`

# `/`
  ### Home Page
  ###### This page will display the splash page, including a feed. The feed will display 6 top most recommended topics, 6 trending topics, 2 recommended topics and infinite scroll showing more topics.
   * `GET /home`

# `/user/:id`
  ### User Page
  ###### This page will display a user's personal page, including followers displayed in number and ordered by most recent.
   * `GET /user`
   * `POST /user`
   * `POST /user/:id/follow`
   * `DELETE /user/:id/follow`

# `/story/:id`
  ### Story Page
  ###### This page will display the story page, including likes displayed in numbers and likes ordered by most recent liker, comments and ordered by first-most commenter to last commenter.

   * `GET /story/:id`
   * `POST /story`
   * `PUT /story/:id`
   * `DELETE /story/:id`
   * `POST /story/:id/comment/`
   * `DELETE /story/:id/comment/:id`
   * `POST /story/:id/likes/`
   * `DELETE /story/:id/likes/:id`

# `/create-story`
  ### Create-story page
  ###### This page will allow a user to create a story and publish it.
   * `GET /create-story`
   * `POST /create-story`

BONUS
# `/Categories`
  ### Categories Page
  ###### This page will display the categories page, split up by topics
   * `GET /categories`




  


