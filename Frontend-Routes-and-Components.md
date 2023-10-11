* `/`
  * `Splash`
* `/login`
  * `LoginPage`
* `/signup`
  * `RegisterPage`
* `/channels/@me`
  * `Main`
    * `ServerIndex`
      * `ServerItem`
    * `DirectMessageThreadIndex`
      * `DirectMessageThreadItem`
    * `LinkIndex`
      * `LinkTypeIndex`; for "Online" friends
        * `LinkTypeItem`
      * `LinkTypeIndex`; for all friends
        * `LinkTypeItem`
      * `LinkTypeIndex`; for "Pending" type links
        * `LinkTypeItem`
      * `LinkTypeIndex`; for "Blocked" type links
        * `LinkTypeItem`
    * `ActiveNowIndex`
      * `ActiveNowItem`
* `/channels/@me/:userId`
  * `Main`
    * `ServerIndex`
      * `ServerItem`
    * `DirectMessageThreadIndex`
      * `DirectMessageThreadItem`
    * `DirectMessageIndex`
      * `DirectMessageItem`
    * `UserProfile`
* `/channels/:serverId/:channelId`
  * `Main`
    * `ServerIndex`
      * `ServerItem`
    * `ChannelIndex`
      * `ChannelItem`
    * `ChannelMessageIndex`
      * `ChannelMessageItem`
    * `MemberListIndex`
      * `MemberListItem`