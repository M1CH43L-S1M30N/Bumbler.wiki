```
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "Emanuel",
        age: 23,
        postIds: [2, 5]
      }

      2: {
        id: 2,
        username: "Nat-Nat",
        age: 18,
        postIds: [1, 3]
      }
    }
    posts: {
      1: {
        id: 1,
        title: "U Miami!!!",
        body: "I start classes at the U next week!!!!",
        authorId: 1
      }
      2: {
        id: 2,
        title: "Netflix :<",
        body: "Netflix suck now. dont @ me",
        authorId: 2
      }
    }
    postLikes: {
      1: {
        likerId: 1,
        postId: 2
      }
      2: {
        likerId: 4,
        postId: 9
      }
    }
  }
  ui: {
    loading: true/false
  }
  errors: {
    login: ["username/password not found"],
    postForm: ["Title must be filled out"]
  }
  session: { currentUserId: 25 }
}
```