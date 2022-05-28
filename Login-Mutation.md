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