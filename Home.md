# Carpe Diem

An application for finding and sharing EDM-related events. Users can host events themselves or browse and RSVP to attend upcoming events.

## [Feature List](https://github.com/christywchen/carpe-diem/wiki#feature-list)

List of features for the app. 

## [Database Schema](https://github.com/christywchen/carpe-diem/wiki#database-schema)

PostgresQL database schema. The database will store information regarding users, events, and attributes related to events.

## [API Documentation](https://github.com/christywchen/carpe-diem/wiki/API-Routes)

API routes that return JSON. Frontend routes will utilize the API routes to access the database from the backend. 

They will take requests from the frontend and create, edit, and modify records in the database.

## [Frontend routes](https://github.com/christywchen/carpe-diem/wiki/Frontend-Routes)

Routes that return HTML pages where users can create events and interact with them.

They will take get post requests from the user and use them to create fetch requests to the API.