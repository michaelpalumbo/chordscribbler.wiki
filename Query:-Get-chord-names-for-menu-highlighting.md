### Query

```javascript
query GetChordHighlighting($username: String!, $scribbleBox: Int) {
  getChordHighlighting(username: $username, scribbleBox: $scribbleBox) {
    scribbleBox
    chordName
  }
}
```

### Variables
- For chord 1 menu, use ```'scribbleBox': 1```
- For chord 2 menu, use ```'scribbleBox': 2```

```javascript
{
  "username": "michael3",
  "scribbleBox": 1,
}
```

### Response

```javascript
{
  "data": {
    "getChordHighlighting": [
      {
        "scribbleBox": 1,
        "chordName": "C major"
      },
      {
        "scribbleBox": 1,
        "chordName": "Bb major"
      }
    ]
  }
}
```