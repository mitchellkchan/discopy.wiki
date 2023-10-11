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
      * `LinkItem`; for "Online" friends
      * `LinkItem`; for all friends
      * `LinkItem`; for "Pending" type links
      * `LinkItem`; for "Blocked" type links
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