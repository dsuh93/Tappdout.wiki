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
        toasts: [1],
        comments: [1],
        checkin_img: "insert/url/here/photo.img" [note to PM, still figuring out where photos are coming from]
      },
      2: {
        rating: 4.0
        description: "I regret nothing. The end"
        userId: 7,
        drinkId: 47,
        createdAt: "01-11-20 08:00:00"
        toasts: [2],
        comments: [2],
        checkin_img: "" [note to PM: if no photo, then checkin won't have photo, just a blank space]
      }
    },
    users: {
      12: {
        id: 12,
        username: "Thor Odinson",
        checkins: [1],
        profile_img: "insert/url/here/photo.img" [note to PM, still figuring out where photos are coming from]
      },
      7: {
        id: 7,
        username: "Ron Swanson",
        checkins: [2],
        profile_img: "assets/photos/default_profile.img" [note to PM, will use a default profile img for profiles without pictures]
      }
    },
    toasts: {
      1: {
        id: 1,
        toaster_id: 7,
        checkin_id: 1
      },
      2: {
        id: 2,
        toaster_id: 12,
        checkin_id: 2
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
        drink_name: "Tropicalia",
        brewery_id: 19,
        abv: 6.6,
        ibu: 65,
        style: "India Pale Ale",
        description: "Balanced, soft, and juicy. Hopped with Citra, Centennial, and Galaxy.",
        checkins: [1],
        drink_img: "insert/url/here/photo.img" [note to PM, still figuring out where photos are coming from]
      },
      47: {
        id: 47,
        drink_name: "Harvest Ale",
        brewery_id: 25,
        abv: 11.5,
        ibu: 0 [note for PM, this will end up saying "no IBU"],
        style: "Ale",
        description: "" [note for PM, this will just be blank],
        checkins: [2],
        drink_img: "assets/photos/default_drink.img" [note to PM, default img should be here]
      }
    },
    breweries: {
      19: {
        id: 19,
        brewery_name: "Creature Comforts Brewing Company",
        brewery_type: "Regional Brewery",
        country: "United States",
        city: "Athens",
        state: "Georgia",
        drinks: [39],
        brewery_img: "insert/url/here/photo.img" [note to PM: still figuring out where img will come from"
      },
      25: {
        id: 25,
        brewery_name: "JW Lees and Co",
        brewery_type: "Micro Brewery",
        country: "England",
        city: "Middleton",
        state: "Greater Manchester England",
        drinks: [47] [note to PM: considering showing avg ratings, will need a has many through association i think...],
        brewery_img: "assets/photos/default_brewery.img"
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false,
    toast: true/false
  },
  errors: {
    login: ["Sorry, incorrect login information, please try again"],
    checkinForm: ["Must include all fields"],
    drinkForm: ["Must include name and brewery"]
  },
  session: { currentUserId: 7 }
}
```