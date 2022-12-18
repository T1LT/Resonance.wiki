```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "John",
        tag: "0001",
        email: "JohnAppleseed@gmail.com",
        status: "online",
        avatar: "profileimage1.png"
      },
      5: {
        id: 5,
        username: "Mark",
        tag: "1337",
        email: "mark1337@gmail.com",
        status: "away",
        avatar: "profileimage2.png"
    },

    servers: {
      1: {
        id: 1,
        name: "John's Server",
        ownerId: 1,
        imageUrl: "serverimage1.png",
      },

      7: {
        id: 7,
        name: "1337Squad",
        ownerId: 5,
        imageUrl: "serverimage2.png",
      }
    },

    server_memberships: {
      1: {
        id: 1,
        user_id: 1,
        server_id: 1
      },

      2: {
        id: 2,
        user_id: 5,
        server_id: 7
      }
    },

    channels: {
      1: {
        id: 1,
        name: "general",
        serverId: 1
      },

      5: {
        id: 5,
        name: "coding"
        serverId: 1
      },

      65: {
        id: 65,
        name: "general"
        serverId: 7
      },
      
      82: {
        id: 82,
        name: "memes",
        serverId: 7
      }
    },

    friendships: {
      8: {
        id: 8,
        user1_id: 1,
        user2_id: 5,
        status: "friends"
      }
    },

    messages: {
      1: {
        id: 1,
        sender_id: 1,
        channel_id: 1,
        body: "test message 1"
        parent_id: null
      },

      6: {
        id: 6,
        sender_id: 5,
        channel_id: 1,
        body: "test message 2",
        parent_id: 1
      },
    }
  },

  ui: {
    loading: false
  },

  errors: {
    signup: ["Password must be 8 characters or more"]
  },

  session: {
    current_user_id: 1
  }
}
```