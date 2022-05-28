Mutation:

```javascript
mutation login($email: String!, $password: String!) {
  login(email: $email, password: $password) {
    _id
    username
    email
  }
}
```

Variables:

```javascript
{
  "email": "nobody@test.com",
  "password": "nope123"
}
```

Note that user signs in with email, not username. 

Returns:

```javascript
{
  "data": {
    "login": {
      "_id": "5ed69238f929eb438c6224be",
      "username": "tester2",
      "email": "test2@test.com"
    }
  }
}
```