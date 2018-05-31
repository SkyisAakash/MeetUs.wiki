# Frontend Routes
* `/login`
* `/signup`
* `/events` - event dashboard
* `/groups` - group dashboard
* `/events/:eventId` - event show
* `/groups/:groupId` - group show
* `/events/:eventId/RSVP` - event RSVP

# API Endpoints
## users
* `GET /api/users` - returns the user information for the User Search feature
* `POST /api/users` - sign up

## groups
* `GET /api/groups` - returns relevant groups ( filtered by relevant params )
* `GET /api/groups/:id` - returns group
* `POST /api/groups` - creates a group
* `Delete /api/groups/:id` - remove a group

## events
* `GET /api/groups` - returns relevant events ( filtered by relevant params )
* `GET /api/groups/:id` - returns event
* `POST /api/groups` - creates an event
* `Delete /api/groups/:id` - remove an event