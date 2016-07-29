### Example Data Structures
#### User
```js
User = {
  admin: true,
  name: "DJ",
  username: "fromal",
  password: "iluvmat"
}
```
#### Events
```js
Events = [
  {
    _id: 1,
    name: "Special Olympics",
    date: "5/29/2016", // Javascript Date Object
    hours: 10,
    checked: false // later this will be used to check if Lauren checked it or not
  },
  {
    _id: 2,
    name: "Blood Drive",
    date: "5/16/2015",
    hours: 3,
    checked: false
  },
]
```
#### Upcoming Events
```js
UpcomingEvent = {
    _id: 1,
    name: "Special Olympics",
    date: "5/29/2016", // Javascript Date Object
    timeStart: "1:00PM", // Not sure how to store yet. Probably as Date object
    timeEnd: "6:00PM",
    hours: 4, // Might auto calculate
    description: "A blah blah blah ... links .. blah .. blah"
  }
```