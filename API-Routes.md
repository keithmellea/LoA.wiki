# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.


## Players

* A logged in user may edit their own account information.

  Edit: 
   - PUT /players/:id
   - DELETE /players/:id

* A logged in user can also follow other users.

 *Create:
  - POST /players/:id/follow

## Scrolls
* A logged in user can create/edit/delete a scroll by interacting with the desk.
  
  Create:  
   - POST /scrolls
   - PUT /scrolls/:id
   - DELETE /scrolls/:id

## Chat

* A logged in user belonging to a specific server can send a message in the log.

  Create:
  - POST /channels/:id/chats

* A logged in user belonging to a specific server can edit or delete messages they've sent.

  Edit:
  - POST /channels/:id/chats/:id
  - DELETE /channels/:id/chats/:id
