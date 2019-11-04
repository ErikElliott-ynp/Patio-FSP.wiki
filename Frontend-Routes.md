Components are organized as follows:
* `Root`
  + `App`
    - `NavBar`
    - (Main Components)
    - `Footer`
### Main Components
* `/`
  + `Splash` - Contains both login and signup. User redirected here if not logged in
    - `LoginForm`
    - `SignupForm`
* `/feed` - User redirected here if logged in and tries to visit login/signup forms
  * `FeedComponent`
    + `PostForm`
    + `PostIndex`
      - `CommentForm`
      - `CommentEditForm`
  + `PostEditForm`
* `/user/user_:id` - Shows profile with User information, post form, and subsequent comment forms.
  + `FeedComponent`
    - `PostForm`
    - `PostIndex` 
      * `CommentForm`
      * `CommentEditForm`
    - `PostEditForm`
  + `ProfileComponent`
    - `ProfileInfo`
    - `PhotoBox`
    - `FriendIndex`
