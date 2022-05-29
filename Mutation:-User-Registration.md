```javascript
mutation addUser($username: String!, $password: String!, $email: String!) {
  addUser(username: $username, password: $password, email: $email) {
    _id
    username
    email
  }
}
```

Variables: 

```javascript
{
  "username": "tester2",
  "password": "test12345",
  "email": "test2@test.com"
}
```

Sample Response:

```javascript
{
  "data": {
    "addUser": {
      "_id": "62917890574cabd2b48a94b3",
      "username": "tester2",
      "email": "[test2@test.com](mailto:test2@test.com)"
    }
  }
}
```