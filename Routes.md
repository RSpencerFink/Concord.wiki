# Routes

## HTML

* GET / StaticPagesController#root

### API ENDPOINTS

**Users**

* GET /api/users - Friends / Members Index
* POST /api/users - Register User
* POST /api/user/:user_id - Add Friend
* DELETE /api/user/:user_id - Remove Friend

**Session**

* POST /api/session - log in
* DELETE /api/session - log out

**Server**

* GET /api/servers - Home Page
* POST /api/servers - New Server
* GET /api/servers/:server_id - Server Page
* POST /api/servers/:server_id - New Channel
* GET /api/servers/:server_id/:channel_id - Channel Page
* POST /api/servers/:server_id/:channel_id - New Chat Message
* PATCH /api/servers/:server_id/:channel_id/:message_id - Edit Chat Message
* DELETE /api/servers/:server_id/:channel_id/:message_id - Delete Chat Message

## FRONTEND ROUTES

* / - Home Page
* /register - Register Page
* /login - Login Page
* /user_id - View User Profile
* /server_id - Server's Default Page
* /server_id/channel_id - Specified channel within a server






