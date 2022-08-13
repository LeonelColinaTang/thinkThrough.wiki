```js
{
    entities: {
        users: {
            1: {
              id: 1,
              email: user@email.com,
              postsMade: [],
              postsCommented: []
            },
            2: {
              id: 2,
              email: anotheruser@email.com,
              postsMade: [],
              postsCommented: []
            }
        },
	posts: {
            1: {
              id: 1,
              title: "My first Post",
              body: "This is the body of the post",
              userId: 1,
              commentsId: [1]
            },
            2: {
              id: 2,
              title: "Life is good",
              body: "Live your life without fear",
              userId: 2,
              commentsId: []
            }
        },
        comments: {
            1: {
              id: 1,
              body: "Life ain't that great",
              userId: 1,
              postId: [2]
            }
        }
    },
    session: {
	currentUser: 1
    },
    ui: {
	modalOpen: true
    },
    errors: {
	login: ["Invalid email or password"]
    }
}
```