### Query
```javascript
query GetHistory($username: String!) {
  getHistory(username: $username) {
    _id
    username
    scribbleText
    scribbleBox
    chordName
    timeStamp
  }
}
```

### Variables

```javascript
{
  "username": "michael3"
}
```

### Response
```javascript
{
  "data": {
    "getHistory": [
      {
        "_id": "6292e210dd924347759d2bc5",
        "username": "michael3",
        "scribbleText": "i can play o canada on guitar, backwards",
        "scribbleBox": 1,
        "chordName": "D major",
        "timeStamp": "May 28, 2022 at 11:01 pm"
      },
      {
        "_id": "6292e1d4dd924347759d2bc3",
        "username": "michael3",
        "scribbleText": "i broke a string",
        "scribbleBox": 1,
        "chordName": "C major",
        "timeStamp": "May 28, 2022 at 11:00 pm"
      }
    ]
  }
}
```