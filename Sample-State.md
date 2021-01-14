```js
{
  entities: {
    checkins: {
      1: {
        id: 1,
        rating: 5.0
        description: "GREAT flavor, goes down like water, ANOTHER!!",
        userId: 12,
        drinkId: 39,
        createdAt: "01-11-20 07:00:00" [note to PM, still need to figure out whether this is the datetime format i want to use],
        totalToasts: 1,
        toasts: [1],
        comments: [1],
        checkinImg: "/assets/photos/default_checkin.img"
      },
      2: {
        rating: 4.0
        description: "I regret nothing. The end"
        userId: 7,
        drinkId: 47,
        createdAt: "01-11-20 08:00:00",
        totalToasts: 1,
        toasts: [2],
        comments: [2],
        checkinImg: "/assets/photos/default_checkin.img"
      }
    },
    users: {
      12: {
        id: 12,
        username: "Strongest Avenger",
        firstName: "Thor",
        lastName: "Odinson",
        email: "godofthunder@gmail.com",
        checkins: [1],
        profileImg: "assets/photos/default_profile.img"
      },
      7: {
        id: 7,
        username: "Duke Silver",
        firstName: "Ron",
        lastName: "Swanson",
        email: "holdmybeer@gmail.com",
        checkins: [2],
        profileImg: "assets/photos/default_profile.img"
      }
    },
    toasts: {
      1: {
        id: 1,
        toasterId: 7,
        checkinId: 1
      },
      2: {
        id: 2,
        toasterId: 12,
        checkinId: 2
      }
    },
    comments: {
      1: {
        id: 1,
        body: "Thor, I like your thinking",
        authorId: 7,
        checkinId: 1
      },
      2: {
        id: 2,
        body: "Ron, son of Swan, a true man of culture",
        authorId: 12,
        checkinId: 2 
      }
    },
    drinks: {
      39: {
        id: 39,
        drinkName: "Tropicalia",
        breweryId: 19,
        abv: 6.6,
        ibu: 65,
        style: "India Pale Ale",
        description: "Balanced, soft, and juicy. Hopped with Citra, Centennial, and Galaxy.",
        checkins: [1],
        avgRating: 3.75,
        drinkImg: "assets/photos/default_drink.img"
      },
      47: {
        id: 47,
        drinkName: "Harvest Ale",
        breweryId: 25,
        abv: 11.5,
        ibu: 0 [note for PM, this will end up saying "no IBU"],
        style: "Ale",
        description: "" [note for PM, this will just be blank],
        checkins: [2],
        avgRating: 4.15,
        drinkImg: "assets/photos/default_drink.img"
      }
    },
    breweries: {
      19: {
        id: 19,
        breweryName: "Creature Comforts Brewing Company",
        breweryType: "Regional Brewery",
        location: "Athens, Georgia, United States",
        drinks: [39],
        avgRating: 4.10,
        breweryImg: "assets/photos/default_brewery.img"
      },
      25: {
        id: 25,
        breweryName: "JW Lees and Co",
        breweryType: "Micro Brewery",
        location: "Middleton, Greater Manchester, England",
        drinks: [47],
        avgRating: 3.95,
        brewery_img: "assets/photos/default_brewery.img"
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false,
  },
  errors: {
    login: ["Sorry, incorrect login information, please try again"],
    checkinForm: ["Must include all fields"],
    drinkForm: ["Must include name and brewery"]
  },
  session: { currentUserId: 7 }
}
```