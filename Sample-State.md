

    session: {
              user_id: 1,
              following: [array of following ids],
              followers: [array of followers ids]
              },
    ui: {
      toggleLoginModal: false,
      toggleSignUpModal: false,
        },
    entities: {
        users: {
                   1: {
                      id: 1,
                      username: demo,
                      email: demo@demo.com
                      }
               }
        reviews: {
                   1: {
                      id: 1,
                      content: "Was good",
                      starRating: 4.5,
                      userId: 1,
                      issueId: 6
                      },
                   2: {
                      id: 2,
                      content: "Was not good",
                      starRating: 1,
                      userId: 1,
                      issueId: 3
                      },
                   3: {
                      id: 3,
                      content: "Alan Moore's gonna Alan Moore",
                      userId: 1,
                      issueId: 30
                      }
                   },
        issues: {
                   1: {
                      id: 1,
                      title: "Uncanny X-Men #33",
                      cover: "(some picture)",
                      issueNumber: 33,
                      volume: 1,
                      comicCredits: [array of creators],
                      description: "Wolverine is in this one?",
                      summary: "Maybe not",
                      publishingDate: 1967-06-10,
                      characterApperances: [array of characters in this 
                                            issue]
                      },
                   2: {
                      id: 2,
                      title: "Amazing Spider Man #8",
                      cover: "(some picture)",
                      issueNumber: 8,
                      volume: 1,
                      comicCredits: [array of creators],
                      description: "Wolverine is in this one too, maybe?",
                      summary: "No, that's the Human Torch",
                      publishingDate: 1964-01-10,
                      characterApperances: [array of characters in this 
                                            issue]
                      }
                 }
         }