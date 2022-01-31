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

## Additional Features:
* **Browsing Events**:
   * When browsing events, users can sort events by category. Only published events are visible.
* **Event Registration**:
   * Authenticated users can click to register for an event.
   * Authenticated users can view their registered events on a separate page.

## Planned Features:
* Users can update their personal information
* All users can see a feed up upcoming events, events by genre, events by artist.
* Events can be tagged and sorted by performing artist(s) and genre(s).
* New artists and genres can be added to the database via the event creation or event updating form if they don't already exist.