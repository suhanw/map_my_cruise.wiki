        {
          entities: {
            routes: {
              1: {
                id: 1,
                userId: '..', // who created the route. disable edit option if not current user.
                name: 'some route',
                city: 'some city',
                createDate: '...',
                distance: '..',
                elevation: '..',
                privacy: '..', // private, public, friends
              },
              2: {},
              3: {}
            },

            workouts: {
              1: {
                id: 1,
                userId: '..', // who logged the workout. disable edit option if not current user.
                routeId: '..', 
                name: 'some workout',
                distance: '..',
                duration: '..',
                privacy: '..', // private, public, friends
                likedUserIds: [1, 2, 3] // to track which users liked the workout
                commentIds: [12, 23, 50]
              },
              2: {},
              3: {}
            },

            comments: {
              1: {
                id: 1,
                body: '..',
                userId: 12 // comment author
              },
              2: {},
              3: {}
            },

            users: {
              1: {
                id: 1,
                username: '..',
                email: '..',
                img_url: '..',
                friendStatus: '..' // yes, pending, no
              },
              2: {},
              3: {}
            }
          },

          ui: {
            loading: true/false,
            sortBy: '...' // mostRecent, oldest, longest, shortest,
            dropDowns: [...]
          },

          errors: {
            login: ["Incorrect username/password combination."],
            signup: ["Please enter all required fields."]
          },

          session: {
            id: 1,
            username: 'tom_cruise',
            img_url: "..."
          }
        }
