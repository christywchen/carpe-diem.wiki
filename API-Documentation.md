## /user
Users can get authenticated. Authenticated users can see events they've published or drafted.
```
GET /
GET /:userId/events/published
GET /:userId/events/drafts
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
Authenticated users can tag events they own by the provided categories.
```
GET /api/categories
```

## /venues
Authenticated users can add and update venues. 
```
GET /api/venues
GET /api/venues/:venueId
POST /api/venues
PATCH /api/venues/:venueId