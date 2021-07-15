# User-facing routes

## `/login`
### Login page
This page displays a login form
* `GET /login`
* `POST /login`

## `/signup`
### Sign up page
This page displays a signup form
* `GET /signup`
* `POST /signup`


## `/`
### Home page
This page is splash page for any users, as well as a navigation bar with login/signup button if they are not logged in and a logged out and club button if they are already logged in.
* `GET /`



## `/clubs`
### Clubs page
This page displays all the clubs, logged in user can view all of the clubs displayed and create a club. Logged in user can click the join button to join the club or click the leave button to leave the club. Logged in user also can click the club card to go into the specific club page.
* `GET /clubs`
* `POST /clubs`



## `/clubs/:id`
### Specific club page
This page displays the details of club including the club's name, club's location, club's organizer, club's members, club's upcoming events. Logged in user can update the information of club they created, delete the club they created. Logged in user can create an event under their own club, and update, delete the events they created. Logged in user can click the attend button to RSVP the events and click the edit RSVP button to change RSVP and logged in user can see a calender which shows all of the events posted by club.
* `GET /clubs/:id`
* `PUT /clubs/:id`
* `DELETE /clubs/:id`



## `/user/:id`
### User profile page
This page displays the logged in user's profile image, name, the club they created, the clubs they are members of and the events they are going to attend.
* `GET /user/:id`
* `PUT /user/:id`
