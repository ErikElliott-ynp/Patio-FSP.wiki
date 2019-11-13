Components are organized as follows:
* `Root`
  + `App`
    - `Modal`
    - `NavBar`
    - (Main Components)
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
* `/user/:userId` - Shows profile with User information, post form, and subsequent comment forms.
  + `FeedComponent`
    - `PostForm`
    - `PostIndex` 
      * `CommentForm`
  + `ProfileComponent`
    - `ProfileInfo`
    - `PhotoBox`
    - `FriendIndex`
