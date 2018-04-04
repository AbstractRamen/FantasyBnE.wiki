```js
{
  entities: {
    listing: {
      1: {
        id: 1,
        picId: [2,12,31],
        name: 'place',
        owner: {
            userId: 4}
      },
      2: {
        id: 2,
        picId: [2,12,31],
        name: 'place',
      },
      3: {
        id: 3,
        picId: [2,12,31],
        name: 'place',
      }
    },
    reviews: {
      11: {
        id: 11,
        author: {
           userId: 123,
           username: "yoyoma",
           imgUrl: "profile.png"
           }
      }
      23: {
        id: 23,
        userId: 2231
      },
      25: {
        id: 25,
        userId: 94
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    errorForm: ["Error"],
  },
  session: {
    user_id: 57,
    sessionToken: 219312
  },
  pictures: {
    id: 231123,
    imgUrl: "listingProfile.png"
  }
}
```