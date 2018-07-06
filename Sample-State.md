# Sample State


```javascript
{
  entities: {
    user: {
      id: 1,
      username: "Simple Simon",
      email: "SimpleSimon@ranch.com"
      imageUrl: "https://i.ytimg.com/vi/0V7FGCtnoJo/maxresdefault.jpg",
      serverIds: [2,5,3,7],
      FriendIds: [54,7,3,1,754,32]
    },
    ui: {
      loading: true/false
      session: { currentUserId: 25 }
      errors: {
        login: ["Invalid Credentials"],
      }
      currentServer: {
        id: 2,
        serverName: "Legalize Ranch",
        serverDescription: "Ranch It UP",
        channelIds: [34,75,23,12],
        memberIds: [54,7,43,23,77]
      }
      currentChannel: {
        id: 75,
        channelName: "Dem Boys",
        channelDescription: "We Dem Boys",
        channelMessageIds: [65,23,6,523,234,63,23,42]
        messages: {
          65: {
            id: 65,
            userId: 1,
            message: "Mind if I hit this Ranch?"
            timeCreated: 12:35,
            timeUpdated: 12:36
          },
          66: {
            id: 66,
            userId: 1,
            message: "No you're good"
            timeCreated: 12:35,
            timeUpdated: 12:36
          }
        }
      }
    }
  }
}

```