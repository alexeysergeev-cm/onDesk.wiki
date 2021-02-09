```js
{
  entities: {
    desks: {
      1: {
        id: 1,
        title: "family trip to Hawaii",
        authorId: 4,
      },
      2: {
        id: 2,
        title: "Space Exploration",
        authorId: 13,
      },
      3: {
        id: 3,
        title: "Electric Vehicles Production",
        authorId: 13,
      }
    },
    users: {
      4: {
        id: 4,
        username: "xEngineer",
        email: "boomba@gmail.com"
      },
      13: {
        id: 13,
        username: "Tsunami322",
        email: "neverLetGo@gmail.com"
      }
    },
    lists: {
      1: {
         id: 1,
         title: 'Items List',
         authorId: 4
      },
      2: {
         id: 2,
         title: 'Recruitment',
         authorId: 13
      }
    },
    papers: {
      22: {
         id: 22,
         title: 'Clothes to pack',
         description: 'Get ready for tropical environment, get the right clothes: shorts, flipflops etc ',
         authorId: 4
      },
      47: {
         id: 47,
         title: 'Recruitment',
         description: 'Hire Scientists and Engineers. Create an excel table.',
         authorId: 13
      },
    },
    comments: {
      1: {
         id: 1,
         body: 'I am excited!',
         authorId: 3
      },
      5: {
         id: 5,
         title: 'I have one Scientist in mind to ask join the team!',
         authorId: 67
      }
    },
    DeskMembership: {
      1: {
         id: 1,
         deskId: 3,
         authorId: 14
      }
    }
  },
  ui:{
    loading: true/false,
    modal: true/false
  },
  errors:{
    login: ["Invalid username or password, please try again"],
    desk: ["Can't have two desks with the same name!"]
  },
  session: {
    currentUserId: 67 
  }
}

 
```