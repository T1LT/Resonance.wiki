# API Endpoints
### session
* **`POST /api/session`** - sign in
* **`DELETE /api/session`** - sign out

### user
* **`GET /api/users`** - user information
* **`POST /api/users`** - sign up

### server
* **`GET /api/servers`** - servers current user is a member of
* **`GET /api/servers/:server_id`** - get server by its ID
* **`POST /api/servers`** - create a new server
* **`PATCH /api/server/:server_id`** - edit server information
* **`DELETE /api/server/:server_id`** - delete server

### channels
* **`GET /api/channels`** - channels current user is a member of
* **`GET /api/channels/:channel_id`** - get channel by its ID
* **`POST /api/channels`** - create a new channel
* **`PATCH /api/channels/:channel_id`** - edit channel information
* **`DELETE /api/channels/:channel_id`** - delete channel

### messages
* **`POST /api/messages`** - create a new message
* **`PATCH /api/messages/:message_id`** - edit a message
* **`DELETE /api/messages/:message_id`** - delete a message

### friendships
* **`GET /api/friendships`** - get all friends of current user
* **`POST /api/friendships`** - create a new friendship
* **`DELETE /api/friendships/:id`** - delete a friendship

### server_memberships
* **`POST /api/server_memberships`** - create new server membership
* **`DELETE /api/server_memberships/:id`** - delete a server membership