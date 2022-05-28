When user selects a chord name from the *first* dropdown menu, for example "C major", then send this query:

```javascript
query firstChord($chord: String!) {
    chordTwoList(chord: $chord) 
}
```

Query Variable:

```
{
  "chord": "C major"
}
```

Response: 

```
{
  "data": {
    "chordTwoList": "[\"Cmaj7\",\"Dm7\",\"Em7\",\"Fmaj7\",\"G7\",\"Am7\",\"Bm7b5\"]"
  }
}
```

Client-side needs to JSON.parse(data.chordTwoList) and populate the chord 2 dropdown with it. 
