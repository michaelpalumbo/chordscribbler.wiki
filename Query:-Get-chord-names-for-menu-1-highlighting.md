### Query

```javascript
query GetChord1Scribbles($username: String!) {
  getChord1Scribbles(username: $username) {
    chordName
  }
}
```

### Variables

```javascript
{
  "username": "michael3",
}
```

### Response

```javascript
{
  "data": {
    "getChord1Scribbles": [
      {
        "chordName": "C major"
      },
      {
        "chordName": "Bb major"
      }
    ]
  }
}
```