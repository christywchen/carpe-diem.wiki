## /user
Users can get authenticated. Authenticated users can see events they've published, drafted, or registered to attend.
```
GET /api/users
GET /api/users/:userId/events/published
GET /api/users/:userId/events/drafts
GET /api/users/:userId/events/registered
```

## /events
Authenticated users can create events and edit or delete events that they own.
```
GET /api/events
GET /api/events/:eventId
POST /api/events
PATCH /api/events/:eventId
DELETE /api/events/:eventId
```

## /categories
Users can get a list of event categories as well as view events by category.
```
GET /api/categories
GET /api/categories/:category/events
```

## /venues
Authenticated users can add and update venues. 
```
GET /api/venues
GET /api/venues/:venueId
POST /api/venues
PATCH /api/venues/:venueId
```

## /registrations
Authenticated users can register or de-register for events.
```
POST /api/registrations
DELETE /api/registrations/events/:eventId/users/:userId
```