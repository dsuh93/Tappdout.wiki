#Backend Routes
---
## HTML
---
- `GET/` `StaticPagesController#root`

## API Endpoints
---
### `users`
- `GET/api/users`: returns an index for users and showing recent checkins in the news feed [note to PM, data will be used to generate a feed that shows most recent checkins onward]
- `GET/api/user/:userId`: returns user profile information, recent checkins, total checkins, and profile picture
- `POST/api/users`: sign up

### `session`
---
- `POST/api/session`: log-in
- `DELETE/api/session`: logout

### `drinks`
---
- `GET/api/drinks`: returns a list of drinks for the search bar
- `GET/api/drinks/:id`: returns the show page for a specific drink, data includes name, brewery_id, type, average ratings, description, total ratings, total checkins, and number of checkins by current user
- `POST/api/drinks`: create a drink
- `PATCH/api/drinks/:id`: edit and update a drink
- `DELETE/api/drinks/:id`: delete a drink

### `brewery`
---
- `GET/api/breweries`: returns a list of breweries for the search bar
- `GET/api/breweries/:id`: returns a show page for a specific brewery, data includes name, logo, city, state, country, average ratings, total beers

### `checkins`
---
- `GET/api/checkins`: returns relevant checkins (filtered by `created_at`)
- `GET/api/checkins/:id`: returns a information for a checkin show page
- `POST/api/checkins`: create a checkin
- `DELETE/api/checkins/:id`: delete a checkin

### `comments`
---
- `POST/api/comments`: create a comment
- `DELETE/api/comments:id`: delete a comment

### `toasts`
---
- `POST/api/toasts`: toast a checkin
` `DELETE/api/toasts/:id`: untoast a checkin

note: breweries will not need a POST because it will already be seeded with an external api (once i figure out how to do that).
note: comments and toasts don't include a `GET` route because these routes render the `api/checkins/show.json.jbuilder` view
