
```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'Jackson5',
        email: 'jackson522@gmail.com',
        about: 'Im an actor'
        }
    },

    topics: {
      1: {
        id: 1,
        name: 'Artificial Intelligence',
      }
    },

    stories: {
      1: { 
        id: 1,
        title: "How I Retired at 40",
        author_id: 5,
        body: "It all started with 3 decisions I made at age 17...",
        topid_id: 4
      }
    },

    follows: {
      1: {
        id: 1,
        user_id: 5,
        followed_id: 6,
        followed_type: 'topic'
      }
    },

    claps: {
      1: {
        id: 1,
        user_id: 3,
        story_id: 4
      }
    },

    responses: {
      1: {
        id: 1,
        story_id: 3,
        user_id: 7,
        parent_id: 3,
        body: "This was an insightful article! While...."
        
      }
    },
  }
  session: {
		currentUser: 1
	},

	ui: {
		modalOpen: true
	},

	errors: {
		userErrors: [],
		sessionErrors: [],
		postErrors: []
	}

}
```