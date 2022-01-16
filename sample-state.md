```javascript
{
  entities: {
    listings: {
      1: {
        id: 1,
        address: "123 North Street",
        listerId: 12,
      },
      2: {
        id: 2,
        address: "975 South Boulevard",
        authorId: 25,
      },
      3: {
        id: 3,
        address: "246 East Drive",
        authorId: 30,
      }
    },
    users: {
      11: {
        id: 11,
        username: "agent_daniel",       
      },
      25: {
        id: 25,
        username: "agent_sally",
      }
    },
    likes: {
        1: {
           id: 1, 
           userId: 2,
           listingId: 1
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    listingForm: ["Listing body cannot be blank"],
  },
  session: { currentUserId: 17 }
}
```