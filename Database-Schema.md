## `Users`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, unique, not null |
| email  | email | unique, not null |
| username  | string | unique, not null |
| firstName  | string | |
| lastName  | string  | | 
| password  | binary | not null |

## `Events`
* Validations for events are at the API and frontend level.
* For instance, if the host chooses to publish the event, the server will check that the record has all the necessary components before sending to the database and publishing on the frontend for the public. 
* If the event remains unpublished (draft), only the event host can access it via the dashboard. The host can complete fields at their discretion until it is ready to be published.

| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, unique, not null |
| name  | string  | |
| startTime  | date  | |
| endTime  | date  | |
| description  | text  | |
| capacity  | integer  | |
| secretLocation | boolean  | |
| virtualEvent | boolean  | |
| eventUrl | text  | |
| imageUrl | text  | |
| published | boolean  | not null |
| hostId | integer  | foreign key, not null |
| venueId  | integer  | foreign key |
| categoryId  | integer  | foreign key |
* `hostId` references `Users` table (id)
* `venueId` references `Venues` table
* `categoryId` references `Categories` table

## `Categories`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, unique, not null |
| name  | string  | unique, not null |

## `Venues`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, unique, not null |
| name  | string  | |
| address  | string  | |
| city  | string  | |
| state  | string  | |
| zip  | string  | |
| lat  | numeric  | |
| lng  | numeric  | |
| published  | boolean  | not null |

## `Registrations`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | primary key, unique, not null |
| userId  | integer  | foreign key, not null |
| eventId  | integer  | foreign key, not null |
* `userId` and `eventId` combination must be unique.
* `userId` references `Users` table
* `eventId` references `Events` table

## `Other Tables`
The database also outlines additional tables, some of which bridge relationships between other tables, including tables for liked events, registered events, artists, and genres. These have not yet been implemented as features in the application and are meant for future updates.