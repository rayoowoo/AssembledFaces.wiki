## Component Hierachy
* `Root`
    * `App`
        * `NavBar`
          * `NavLogo`
          * `NavSearch`
          * `NavOptions`
        * _main components_
        * `Footer`
          * `Languages`
          * `FooterContent`

## Routes for Main Components

### `/`
    * `SessionForm` if not logged in
    * `NewsFeed` if logged in
        * `NewsFeedSideNav`
        * `NewsFeedMain`
          * `PostForm`
          * `PostIndex`
            * `PostItem`
              * `PostContent`
              * `PostMenu`
              * `CommentsIndex`
                * `CommentItem`
                * `CommentMenu`
              * `CommentForm`
    * `NewsFeedRightBar`

### `/user/:userId`
    * `Profile`
        * `ProfilePictureArea`
          * `CoverPicture`
             * `CoverPictureForm`
          * `ProfilePicture`
             * `ProfilePictureForm`
        * `ProfileNav`
            * `ProfileNavItem`
        * `ProfileSideBar`
            * `ProfileIntro`
                * `ProfileIntroBio`
                * `ProfileIntroInformation`
            * `ProfilePhotos`
                * `ProfilePhotoIndex`
                    * `ProfilePhotoIndexItem`
            * `ProfileFriends`
                * `ProfileFriendIndex`
                    * `ProfileFriendItem`
        * `ProfileMain`
            * `ProfileTimeline`
              * `ProfilePostForm`
              * `ProfilePostIndex`
                * `ProfilePostItem`

### `/users/:user_id/about`
  * `About`
    * `UserInformation`
      * `UserInformationSideNav`
      * `UserInformationMain`
    * `AboutFriendIndex`
    * `AboutPhotoIndex`

### `/users/:user_id/friends`
  * `FriendSearch`
  * `FriendIndex`
    * `FriendItem`

### `/users/:user_id/photos`
   * `PhotoIndex`
     * `PhotoItem`
   * `PhotosForm`

### `/users/:user_id/posts/post_id`
  * `PostItem`
    * `PostContent`
    * `PostMenu`
    * `CommentsIndex`
      * `CommentItem`
        * `CommentMenu`
    * `CommentForm`

### `/users/:user_id/friends/requests`
  * `FriendRequestsIndex`
    * `FriendRequestsIndexItem`

### `/notifications`
  * `NotificationIndex`
    * `NotificationItem`

### `/settings`
  * `Settings`
    * `SettingsSideNav`
    * `SettingsMain`
        * `SettingsMainItem`
        * `SettingsForm`