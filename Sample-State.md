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
        user_id: 1,
        caption: "Let's go Warriors!"
      },
      2: {
        id: 2,
        user_id: 3,
        caption: "Had a great time with some friends in SF"
      },
      3: {
        id: 3,
        user_id: 2,
        cpation: "Dinner with bae"
      }
    },
    likes: {
      1: {
        id: 1,
        user_id: 2,
        post_id: 3
      },
      2: {
        id: 2,
        user_id: 1,
        post_id: 2
      }
    },
    followings: {
      1: {
        id: 1,
        follower_id: 3,
        followee_id: 1
      },
      2: {
        id: 2,
        follower_id: 1,
        followee_id: 2
      }
    },
    comments: {
      1: {
        id: 1,
        user_id: 2,
        post_id: 1,
        body: "Nice one!"
      },
      2: {
        id: 2,
        user_id: 3,
        post_id: 2,
        body: "tfti"
      },
      3: {
        id: 3,
        user_id: 1,
        post_id: 3,
        body: "Congrats girl!!"
      }
    }
  },
  errors: {
    login: ["Incorrect username/password combination."],
    comment: ["Comment cannot be blank."]
  },
  session: {
    current_user_id: 1
  }
};




```