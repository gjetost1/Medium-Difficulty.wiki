### API-Routes

## Likes

* Logged In User can like a comment.    /API/comments/like/:commentId `PATCH`       /-/     API/likes/:commentId `POST`
* Logged In User can like a story.      /API/story/like/:storyId `PATCH`            /-/     API/likes/:storyId `POST`
* Logged In User can unlike a comment.  /API/comments/unlike/:commentId `PATCH`     /-/     API/likes/:commentId `DELETE`
* Logged In User can unlike a story.    /API/comments/unlike/:storyId `PATCH`       /-/     API/likes/:storyId `DELETE`

## Followers

* Logged In User can follow another User.        /API/follow/:userId `POST`
* Logged In User can unfollow a followed User.   /API/follow/:userId `DELETE`

## Comments

* Logged In User can comment on a story.        /API/comments/create/:storyId `POST`
* Logged In User can edit an owned comment.     /API/comments/edit `PATCH`
* Logged In User can delete an owned comment.   /API/comments/delete `DELETE`

## Bookmarks (BONUS)