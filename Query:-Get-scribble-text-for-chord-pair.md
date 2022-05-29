### Query

```javascript
query GetChordPairScribble($username: String!, $scribbleBox: Int!, $chord1: String!, $chord2: String!) {
  getChordPairScribble(username: $username, scribbleBox: $scribbleBox, chord1: $chord1, chord2: $chord2) {
    scribbleBox
    username
    chord1
    chord2
    scribbleText
  }
}
```

### Variables

```javascript
{
  "username": "abdi123",
  "scribbleBox": 3,
  "chord1": "C major",
  "chord2": "Am7"
}
```

### Response

```javascript
{
  "data": {
    "getChordPairScribble": {
      "scribbleBox": 3,
      "username": "abdi123",
      "chord1": "C major",
      "chord2": "Am7",
      "scribbleText": "This is in every song ever"
    }
  }
}
```
