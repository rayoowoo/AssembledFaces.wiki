## Component Hierachy
* `Root`
    * `App`
        * `NavBar`
        * _main components_
        * `Footer`

## Routes for Main Components

### `/`
    * `SessionForm` if not logged in
    * `NewsFeed` if logged in
        * `NewsFeedSideNav`
        * `NewsFeedMain`
            * `PostForm`
            * `PostIndex`
        * `NewsFeedBar`

### `/user/:userId`
    * `Profile`
        * `CoverPicture`
        * `ProfilePicture`
        * `ProfileNav`
            * `ProfileNavItem`
        * `ProfileSideBar`
            * `ProfileIntro`
                * `ProfileIntroBio`
                * `ProfileIntroInformation`
            * `ProfilePhotos`
                * `ProfilePhotosIndex`
                    * `ProfilePhotosIndexItem`
            * `ProfileFriends`
                * `ProfileFriendsIndex`
                    * `ProfileFriendsItems`
        * `ProfileMain`
            * `Timeline`
              * `PostForm`
              * `PostIndex`

### `/users/:user_id/about`
  * `About`
    * `UserInformation`
      * `UserInformationSideNav`
      * `UserInformationMain`
    * `FriendsIndex`
    * `PhotosIndex`

### `/users/:user_id/friends`
   * `FriendsIndex`

### `/users/:user_id/photos`
   * `PhotosIndex`

### `/users/:user_id/posts/post_id`
  * `PostContent`

### `/users/:user_id/friends/requests`
  * `FriendRequestsIndex`
    * `FriendRequestsIndexItem`

### `/settings`
  * `Settings`
    * `SettingsSideNav`
    * `SettingsMain`
        * `SettingsMainItem`