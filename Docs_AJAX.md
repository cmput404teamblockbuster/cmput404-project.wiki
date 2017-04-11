# Ajax Usage
> NOTE: All Ajax calls are in the JS files under the directory `root/static/js/components/Requests`

Our front-end uses AJAX primarily to communicate with our back-end. All of the AJAX requests being made are to our own server except for the one to https://github.com. All request to other servers via nodes are handled by the back-end server. It uses many of the objects and API calls as described in [our documentation](https://github.com/cmput404teamblockbuster/cmput404-project/wiki/Docs)
in addition to those, we also have some requests that are meant only to be used by the front-end. 

# The AJAX requests being made by our front-end on the page...

### Multiple pages:
* GET to service/api/author/me/ on all pages
    * Returns the [author object](Docs#an-author-object)for the currently authorized user
* POST to service/api/posts/{post_id}/comments/ on the "My Stream", "Profile", and "Public Posts" pages
    * Sends the text written in a "Write a comment..." field to the server ass a [comment object](Docs#a-comment-object) to be added as a comment to the chosen post. Is sent when a "SEND" button is clicked 
* POST to service/api/friendrequest/{relationship_object_id}/ on a "Profile" or "My Friends" page:
    * This is used to update one of the authorized user's relationships. Hitting a "SEND FRIEND REQUEST", "ACCEPT, "IGNORE", "DEFRIEND", or a "CANCEL" button will send to appropriate [relationship object](Docs#a-user-relationship-request) to the server to update the relationship. 

### The search button:
* GET to service/api/author/all/
    * Returns a list of all of the [authors](Docs#an-author-object) present on the server

### Login Page:
* POST service/api/register/
   * Used when the registration form is completed and submitted to send the registration info
* POST service/obtain-auth-token/
   * Used when the login button is pressed to send the login info

### Service/friends/ "My Friends" page:
* GET to service/api/friendrequest/
    * Returns a list of [authors](Docs#an-author-object) who have send a friend request to the authorized user that has yet to be accepted or rejected
* GET to service/api/author
    * Returns a list of [authors](Docs#an-author-object) who are friends with the authorized user
* GET to service/api/author/me/followers/
    * Returns a list of [authors](Docs#an-author-object) who are following the authorized user
* GET to service/api/author/me/following/
    * Returns a list of [authors](Docs#an-author-object) who the authorized user is following

### service/ "My Stream" page:
* GET to service/api/author/posts/
    * Returns a list of all of the [posts](Docs#a-post-object) from authors who the authorized user is following or friends with
* POST to service/api/posts/
    * Sends a [post](Docs#a-post-object) in order to create (via the "SUBMIT" button) or edit (via a post's edit button) a post. Uses the data filled into the "Make a new post" form created; or the privacy chosen in the dialog when editing. If a post is created or edited it will receive status code 201. 
* DELETE to service/api/posts/
    * Sends a request to delete the post who trashbin icon was clicked. Will receive status code 204 if the post is successfully removed.

### service/profile/{author_id}/ "{displayName}'s Profile" page:
* GET to service/api/author/{author_id}/
    * Returns all of the posts of the given [author](Docs#an-author-object) that are viewable by the currently authorized user.
* GET to service/api/author/me/relationship/{author_id}
    * Returns the [relationship object](Docs#a-user-relationship-request) that exists between the authorized user and the given author. If there is no relation, a null value will be returned.   
* GET to https://api.github.com/users/{Github username from author's github url}/public?page={current_page}
    * Returns the users recent github activity. This can be navigated via pages which will each send a request to the next or previous "current_page"
* POST to service/api/author/{author_id}/
    * Used to edit an authorized profile when the "EDIT" button is clicked and a "Github" and or "Bio" is set in the dialog 

### service/public page:
* GET to service/api/posts/all/
    * Returns a list of all of the [posts](Docs#a-post-object that are publicly accessible on our server as well as on all of the currently allowed nodes. 
