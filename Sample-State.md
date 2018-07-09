# Sample State


```javascript
{
  entities: {
   users: {
      1: {
         id: 1,
         img_url: 'dsflak/asdf/'
         username: 'spencer',
         serverMerbershipIds: [1,2,3]
       }
    },
    servers: {
        1: {
            id: 1,
            serverName: 'myServer',
            chanelIds: [1,2,3,4]
        }
    },
     channels: {
          1: {
              id: 1,
              chanelName: 'myChannel',
              messageIds: [1,2,3,4,5]
           }
      },
      messages: {
           1: {
               id: 1,
               body: 'my first message',
               authorId: 1,
               channelId: 3
           }
       }

  }
  ui: {
      loading: true/false
      currentUserId: 13
      currentServerId: 2,
      currentChannelId: 75
      errors: {
        session: ["Invalid Credentials"],
        server: []
      }
    }
  }
}

```