## Authentication Feature: Account Login/Signup
* Users can sign up, log in, log out
* Unauthenticated users can see a feed of events on the homepage
* Once authenticated, users can also see events that pertain to them as well as create events.

## Key Feature: Events
Users can create, read, update, and delete events.
*  **Event Creation**: 
   * Users can host events and add details about venue location, event capacity, event type, headlining and supporting artists, and add a description about the event. Events can also be marked as secret, where the specific address is only revealed to registered guests on the day of the event.
*  **View Event**: 
   * Each published event will have its own details page that has all the details about the event so that guests can get more information about events and register to attend.
   * Unpublished events will only be viewable to the event host and need to pass API and frontend validations before being available for public view.
*  **Update Event**: 
   * Hosts can update information about the event after creating it.
   * Hosts can cancel an event. Canceled events are automatically deleted from the database after 60 days.
* **Delete Event**:
   * Hosts can delete an event.

## Additional Features:
* All users can see a feed up upcoming events, events by genre, events by artist.
* Logged in users can register attend an event.
* Logged in users can 'like' an event so it is bookmarked for them.