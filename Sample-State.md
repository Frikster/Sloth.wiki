```
{
  entities: {
    channels: {
      1: {
        id: 1,
        name: "Transhumanism",
        direct_message_channel: "false",
        author_id: 11,
      },
      2: {
        id: 2,
        name: "Brain-Computer-Interfacing",
        direct_message_channel: "false",
        author_id: 25,
      },
      3: {
        id: 3,
        name: "Goose",
        direct_message_channel: "true",
        author_id: 11,
      }
    }
    messages: {
      1: {
        id: 1,
        body: "Technocracy?",
        author_id: 11,
        channel_id: 1,
      },
      2: {
        id: 2,
        body: "Sure, why not",
        author_id: 25,
        channel_id: 1,
      },
      3: {
        id: 3,
        body: "Do you think a brain in a cultured neuronal network feels pain?",
        author_id: 25,
        channel_id: 2,
      },
      4: {
        id: 4,
        body: "Maybe",
        author_id: 11,
        channel_id: 2,
      },
      5: {
        id: 5,
        body: "See you at 8",
        author_id: 25,
        channel_id: 3,
      },
      6: {
        id: 6,
        body: "Are you here yet?",
        author_id: 11,
        channel_id: 3,  
    }
    },
    users: {
      11: {
        id: 11,
        username: "Goose",
        email: "goose@goose.com"       
      },
      25: {
        id: 25,
        username: "Frikster",
        email: "sloth@sloth.com"
      }
    },
    channel_users : {
        byId : {
            1 : {
                id : 1,
                user_id : 11,
                channel_id : 1
            },
            2 : {
                id : 2,
                user_id : 25,
                channel_id : 1,
            },
            3 : {
                id : 3,
                user_id : 25,
                channel_id : 2
            }
        },
        allIds : [1, 2, 3]
​     }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    slackForm: ["Slack body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```