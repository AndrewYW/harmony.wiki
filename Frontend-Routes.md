## Component Structure

+ `Root`
    + `NavBar`
    + `App`
        + Main components
## Routes defined in `App` to render main components:

#### Logged Out
+ `/`
    + `Splash/Landing`
+ `/login`
    + SessionForm
+ `/signup`
    + SessionForm

#### Logged In    
+ `/channels/@me`
    + ServerList
        + ServerItem
    + FriendsListIndex [Same as ChannelList]
+ `/channels/@me/:discord_id`
    + ServerList
        + ServerItem
    + ChannelList
        + ChannelItem [Channel Name or Voice Group]
    + ChannelMessageContainer
        + ChannelMessageHeader
        + DirectMessageList
        + DirectMessageForm
+ `/channels/:server_id/:channel_id`
     + ServerList
        + ServerItem
    + ChannelList
        + ChannelItem
    + ChannelMessageContainer
        + ChannelMessageHeader
        + ChannelMessageList
        + ChannelMessageForm
    + UserList
        + UserItem