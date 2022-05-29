*when user hits 'enter' or clicks somewhere outside of focused chordScribble box, which triggers a new line in history, run this to store in database:*

### Mutation
```javascript
mutation UpdateHistory($username: String!, $scribbleText: String!, $scribbleBox: Int!, $chordName: String!) {
  updateHistory(username: $username, scribbleText: $scribbleText, scribbleBox: $scribbleBox, chordName: $chordName) {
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
  "username": "michael3",
  "scribbleText": "i broke a string",
  "scribbleBox": 1,
  "chordName": "C major"
}
```

### Response
```javascript
{
  "data": {
    "updateHistory": {
      "username": "michael3",
      "scribbleText": "i broke a string",
      "scribbleBox": 1,
      "chordName": "C major",
      "timeStamp": "1653791790062"
    }
  }
}
```

