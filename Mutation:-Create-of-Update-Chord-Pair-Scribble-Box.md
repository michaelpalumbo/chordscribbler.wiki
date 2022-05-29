### Mutation Code 
```javascript
mutation ChordPairScribble($username: String!, $scribbleText: String!, $scribbleBox: Int!, $chord1: String!, $chord2: String!) {
  chordPairScribble(username: $username, scribbleText: $scribbleText, scribbleBox: $scribbleBox, chord1: $chord1, chord2: $chord2) {
    username
    scribbleText
    scribbleBox
    chord1
    chord2
  }
}

```

### Variable
This will be for the ChordPairScribble
```javascript
{
  "username": "abdi123",
  "scribbleText": "This is in every song ever",
  "scribbleBox": 3,
  "chord1": "C major",
  "chord2": "Am7"
}

```

### Response
This will be the expected response for ChordPairScribble
```javascript
{
  "data": {
    "chordPairScribble": {
      "username": "abdi123",
      "scribbleText": "This is in every song ever",
      "scribbleBox": 3,
      "chord1": "C major",
      "chord2": "Am7"
    }
  }
}

```