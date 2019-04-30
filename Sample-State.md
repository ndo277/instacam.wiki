``` javascript

{
  entities: {
    users: {
      1: {
        id: 1,
        username: "_nhdo",
        name: "Nhat"
      },
      2: {
        id: 2,
        username: "therock"
      },
      3: {
        id: 3,
        username: "jessintime",
        name: "Jessica"
      }
    },
    posts: {
      1: {
        id: 1,
        userId: 1,
        caption: "Let's go Warriors!"
      },
      2: {
        id: 2,
        userId: 3,
        caption: "Had a great time with some friends in SF"
      },
      3: {
        id: 3,
        userId: 2,
        caption: "Dinner with bae"
      }
    },
    likes: {
      1: {
        id: 1,
        userId: 2,
        postId: 3
      },
      2: {
        id: 2,
        userId: 1,
        postId: 2
      }
    },
    followings: {
      1: {
        id: 1,
        followerId: 3,
        followeeId: 1
      },
      2: {
        id: 2,
        followerId: 1,
        followeeId: 2
      }
    },
    comments: {
      1: {
        id: 1,
        userId: 2,
        postId: 1,
        body: "Nice one!"
      },
      2: {
        id: 2,
        userId: 3,
        postId: 2,
        body: "tfti"
      },
      3: {
        id: 3,
        userId: 1,
        postId: 3,
        body: "Lookin' good!!"
      }
    }
  },
  errors: {
    login: ["Incorrect username/password combination."],
    comment: ["Comment cannot be blank."]
  },
  session: {
    currentUserId: 1
  }
};
```