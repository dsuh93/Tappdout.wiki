#MVP List
---
### 1. Hosting on Heroku (1/19/29, 1 day)

### 2. New account creation, login, and guest/demo login (01/20/21, 1 days)
- users can sign up, sign in, log out with a demo login provided
- features such as check-ins, drinks CRUD, and home page only available after logging in  

### 3. Drinks CRUD (1/22/21, 2 days)
- allow user to add a new beer from brewery show page
- users can create beer with the following:
    - beer name, brewery name (dropdown selection), ABV, IBU (names are mandatory)
    - Style (default 'select a style', choices will be limited from 5-10, dropdown menu, mandatory)
    - Description (limit 750 characters, chars available in lower right corner)
- includes button for submission
- on submit, redirect to show page for new beer, includes all details
- user can edit and update a beer from beer show page
- user can delete beer
- user can create, edit, and destroy a brewery (bonus)

### 4. Checkins (1/24/21, 2 days)
- user can checkin a beer from beer's index or show page
- user can write description with 255 character limit
- user can add photo
- user can add rating
- user can add venue (bonus)
- user can delete a checkin

### 5. Home Page and Checkins on any Show page (1/26/21, 2 days)
- users can see checkins from other users
    - users can see ratings, beer type, and photo
- users can toast other users checkins
- users can comment on other users checkins
- users can edit or delete comments
- users can also untoast
- users can access beer and brewery show pages  
- users can access page of venue (bonus)

### 6. Profile (1/28/21, 1 day)
- user can see their recent activity
- user can see banner at top with counts for total beers, and unique beers
- user can see their wish list (bonus)
- users can now see other users profiles (bonus)

### Bonus
- Friendships (1 day)
    - users can add friends, friend check-ins show on recent friend activity page
- Search (1 day)
    - users can search for beers, breweries, or venues
    - may try using external api for beer/brewery database

### 7. Production README (01/29/21, 0.5 days)