```js
{
    entities: {
        users: {
            id:
            email:
            postsMade: []
            postsCommented: []
        },
	posts: {
            id:
            title:
            body:
            userId: 
            commentsId: []
        },
        comments: {
            id:
            body:
            userId:
            postId: []
        }
    },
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
}```