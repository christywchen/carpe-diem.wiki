## Authentication Feature: Account Login/Signup
* Users can sign up, log in, log out
* Unauthenticated users can see a feed of events on the homepage
* Once authenticated, users can also see events that pertain to them as well as create events.

## Key Feature: Events
Users can create, read, update, and delete events.
*  **Event Creation**: 
   * Users can host events and add details about venue location, event capacity, event category, and add a description about the event. Events can also be marked with a secret location, where the specific address is only revealed to guests on the day of the event. Events can be virtual streams or physically located. Events can be created as drafts and published later on or published immediately upon creation.
*  **View Event**: 
   * Each published event will have its own details page that has all the details about the event so that guests can get more information about events.
   * Unpublished events will only be viewable to the event host and need to pass API and frontend validations before being available for public view.
*  **Update Event**: 
   * Hosts can update information about the event after creating it.
   * Hosts can delete drafted and published events.
* **Delete Event**:
   * Hosts can delete an event.

## Planned Features:
* All users can see a feed up upcoming events, events by genre, events by artist.
* Logged in users can register attend an event.
* Logged in users can 'like' an event so it is bookmarked for them.