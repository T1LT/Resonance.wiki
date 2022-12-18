```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        handle: "fakeUser#0001",
        email: "faker@gmail.com",
        avatar: "faker.png",
        status: 'online'
      }
    },

    servers: {
      1: {
        id: 1,
        ownerId: 33,
        name: "Village People Fans",
        imageUrl: "server1.png",
        public: true 
      },

      42: {
        id: 42,
        ownerId: 3,
        name: "Anonymous",
        imageUrl: "server42.png",
        public: false
      }
    },

    channels: {
      1: {
        id: 1,
        serverId: 1,
        name: "general"
      },

      400: {
        id: 400,
        serverId: 1,
        name: "music"
      },

      77: {
        id: 77,
        serverId: 42,
        name: "general"
      },
      
      808: {
        id: 808,
        serverId: 42,
        name: "hacking tips"
      }
    },

    friendships: {
      30: {
        id: 30,
        userId: 1,
        friendId: 15
      }
    },

    directMessages: {
      1: {
        id: 1,
        senderId: 1,
        parentDmId: null,
        body: "greetings comrade"
      },

      5: {
        id: 5,
        senderId: 3,
        parentDmId: 1,
        body: "greetings fellow hacker"
      }
    },

    messages: {
      1: {
        id: 1,
        senderId: 1,
        channelId: 1,
        parentId: null,
        body: "has anyone actually gone down to the YMCA?"
      },

      40: {
        id: 40,
        senderId: 13,
        channelId: 1,
        parentId: 1,
        body: "not me..."
      },

      608: {
        id: 608,
        senderId: 3,
        channelId: 1,
        parentId: 1,
        body: "I have! I got myself clean, had a good meal, and hung out with all the boys!"
      }
    }
  },

  ui: {
    loading: false,
    modal: false
  },

  session: {
    currentUserId: 1
  },

  errors: {
    login: ["Invalid email or password"]
  }
}
```