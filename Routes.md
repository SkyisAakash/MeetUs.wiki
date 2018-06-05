# Frontend Routes
* `/login`
* `/signup`
* `/events` - event dashboard
* `/groups` - group dashboard
* `/events/:eventId` - event show
* `/groups/:groupId` - group show
* `/events/:groupId/events` - event show
* `/events/:eventId/RSVP` - event RSVP
* `/search/` - search results

# API Endpoints
## `users`
* `GET /api/users` - returns the user information for the User Search feature
* `POST /api/users` - sign up

## `groups`
* `GET /api/groups` - returns relevant groups using search ( filtered by relevant params )
* `GET /api/groups/:id` - returns group
* `POST /api/groups` - creates a group
* `DELETE /api/groups/:id` - remove a group

## `events`
* `GET /api/events` - returns relevant events using search ( filtered by relevant params )
* `GET /api/events/:id` - returns event
* `POST /api/events` - creates an event
* `DELETE /api/events/:id` - remove an event