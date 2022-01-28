## /events
The root url `/` automatically redirects all authenticated and unauthenticated users to `/categories/all/events/all`, which houses a list of all upcoming events. Other pages that branch off this route are pages for viewing individual events, creating events, and editing events.

```
GET /
GET /events
GET /events/new
GET /events/:eventId
GET /events/:eventId/edit
```

## /categories
Routes to view all events or events by category.
```
GET /categories/all/events/all
GET /categories/:categoryId/events/all
```

## /login
If unauthenticated users try to access `/events/new` to create a new event, they will be redirected to a login page.

```
GET /login
```

## /dashboard
A dashboard in which authenticated users can view the events they've published or drafted. `/dashboard` automatically redirects to ``/dashboard/all``

Users can also view their event registrations at ```/dashboard/tickets```

```
GET /dashboard
GET /dashboard/all
GET /dashboard/published
GET /dashboard/drafts
GET /dashboard/tickets
```