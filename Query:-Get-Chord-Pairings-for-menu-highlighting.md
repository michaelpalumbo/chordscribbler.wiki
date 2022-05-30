### Query Code 
```javascript
query GetChordPairHighlighting($username: String!) {
  getChordPairHighlighting(username: $username) {
    username
    chord1
    chord2
  }
}
```
### Variable
```javascript
{
  "username": "abdi123"
}
```
### Response
```javascript
{
  "data": {
    "getChordPairHighlighting": [
      {
        "username": "abdi123",
        "chord1": "C major",
        "chord2": "Am7"
      },
      {
        "username": "abdi123",
        "chord1": "G major",
        "chord2": "Bb"
      }
    ]
  }
}

```