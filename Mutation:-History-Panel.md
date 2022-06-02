*when user hits 'enter' or clicks somewhere outside of focused chordScribble box, which triggers a new line in history, run this to store in database:*

### Mutation
```javascript
mutation Mutation($username: String!, $historyItem: String!) {
  updateHistory(username: $username, historyItem: $historyItem) {
    username
    historyItem
  }
}
```

### Variables
```javascript
{
  "username": "michael3",
  "historyItem": "i play bassslly\n"
}
```

### Response
```javascript
{
  "data": {
    "updateHistory": {
      "username": "michael3",
      "historyItem": "i play bassslly\n"
    }
  }
}
```

