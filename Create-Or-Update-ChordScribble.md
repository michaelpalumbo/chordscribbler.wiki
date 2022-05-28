### Mutation Code
```javascript

mutation ChordScribble($username: String!, $scribbleText: String!, $scribbleBox: Int!, $chordName: String!) 
{
  chordScribble(username: $username, scribbleText: $scribbleText, scribbleBox: $scribbleBox, chordName: $chordName) {
    _id
    username
    scribbleText
    scribbleBox
    chordName
  }
}

```
### Variable

```javascript
{
  "username": "abdi123",
  "scribbleText": "finger is great",
  "scribbleBox": 2,
  "chordName": "C major"
}

```

### Response
```javascript
{
  "data": {
    "chordScribble": {
      "_id": "629278d7fe14223c87b50d35",
      "username": "abdi123",
      "scribbleText": "finger is great",
      "scribbleBox": 2,
      "chordName": "C major"
    }
  }
}
```