# Default  
All users can make the following requests. Each request will be a different function in the app.

## `api/token`
#### `POST` 
Send username and password, get back token. **This token is required for all requests**


## Users

## `api/users/`
#### `POST` 
Create a new user
#### `GET`
List of all users for people like Lauren that need access to that.

## `api/users/:userID`
#### `GET` 
Example return
```js
{
 _id: "32a48f90a23f4",
 username: "jwalker",
 events: [
  "765cv3234caf",
  "86435gsdsgs4"
 ]
}
```

## Events

## `api/users/:userID/events`
#### `GET` 
Gives back a list of all of the user's events.
#### `POST`
Create a new event

## `api/users/:userID/events/:eventID`
#### `GET`
#### `PUT`
#### `DEL`

## `api/upcoming-events`
#### `GET` 
Gives back a list of all events specifically entered by Fromal. This will be used for an upcoming events section.
#### *query* `name`
By passing in a name query parameter, it will return only those that contain the passed in name (case insensitive). This is what will be used for the auto complete when creating a new event. 


# Admin  
These are only accessible by Lauren and Fromal. Admins will have a `admin: true` flag when their User is created. Middleware will be used on the following routes that check if the token is a token of an admin.

## `api/upcoming-events`
#### `POST`
Create a new upcoming event that will display when other's do a `GET`.
#### `PUT`
Incase Fromal needs to fix something about an event.

## `api/users/:userID/events/:eventID/check`
#### `POST`
Lauren will be the only person allowed to `POST` to this route to mark the events as "checked". 
#### `GET`
This just returns if that event is checked or not.
