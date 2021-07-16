# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

# Clubs
- A logged-in user may update any club they host.
  - PUT `/api/clubs/:id` --- PUT route to update a club



# Joining Clubs
- A logged-in user may join or leave any club associated to their school.
  - POST `/api/clubs/:id/join` --- POST route to join a club
  - DELETE `/api/clubs/:id/leave` --- DELETE route to leave a club


# Events
- A logged-in user may create, update and delete any event they host.
  - POST `/api/events/:id` --- POST route to create an event
  - PUT `/api/events/:id` --- PUT route to update an event
  - DELETE `/api/events/:id` --- DELETE route to delete an event

# RSVP
- A logged-in user may RSVP to any event for a club they are member of as well as change their response.
  - POST `/api/rsvp/:id/` --- POST route to create an RSVP
  - DELETE `/api/rsvp/:id/` --- DELETE route to delete an RSVP
