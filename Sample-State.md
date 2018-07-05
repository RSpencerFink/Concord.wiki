# Sample State


```javascript
{
  entities: {
    user: {
      id: 1,
      username: "Simple Simon",
      email: "SimpleSimon@ranch.com"
      image_url: "https://i.ytimg.com/vi/0V7FGCtnoJo/maxresdefault.jpg",
      server_ids: [2,5,3,7],
      friend_ids: [54,7,3,1,754,32]
    },
    current_server: {
      id: 2,
      server_name: "Legalize Ranch",
      server_description: "Ranch It UP",
      channel_ids: [34,75,23,12],
      member_ids: [54,7,43,23,77]
    }
    current_channel: {
      id: 75,
      channel_name: "Dem Boys",
      channel_description: "We Dem Boys",
      channel_message_ids: [65,23,6,523,234,63,23,42]
    }
    messages: {
      65: {
        id: 65,
        user_id: 1,
        message: "Mind if I hit this Ranch?"
        time_created: 12:35,
        time_updated: 12:36
      },
      66: {
        id: 66,
        user_id: 1,
        message: "No you're good"
        time_created: 12:35,
        time_updated: 12:36
      }
    }
    ui: {
      loading: true/false
    },
    errors: {
    login: ["Invalid Credentials"],
  },
    session: { currentUserId: 25 }
  }
}
```