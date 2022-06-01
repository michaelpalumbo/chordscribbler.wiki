### Query
```javascript
query GetUsernameFromEmail($email: String!) {
  getUsernameFromEmail(email: $email) {
    email
    username
  }
}
```

### variable
```javascript
{
   email:"email@emai.com"
}

### response

```javascript
{
  "data": {
    "getUsernameFromEmail": {
      "email": "info@palumbomichael.com",
      "username": "michael"
    }
  }
}
```