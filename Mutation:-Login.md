Mutation:

```javascript
mutation login($email: String!, $password: String!) {
  login(email: $email, password: $password) {
    token
    user {
      _id
    }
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
      "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJkYXRhIjp7InVzZXJuYW1lIjoidGVzdGVyMiIsImVtYWlsIjoidGVzdDJAdGVzdC5jb20iLCJfaWQiOiI1ZWQ2OTIzOGY5MjllYjQzOGM2MjI0YmUifSwiaWF0IjoxNTkxMTI2NjAxLCJleHAiOjE1OTExMzM4MDF9.6KtXEF3-PJrSUQGhWOSWpuLC-_cTF56Ar2Fn3SP0ZZM",
      "user": {
        "_id": "5ed69238f929eb438c6224be"
      }
    }
  }
}
```
*NOTE*: The returned token needs to be set as an HTTPS header when running subsequent queries:
```javascript
{
"Authorization": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJkYXRhIjp7InVzZXJuYW1lIjoidGVzdGVyMiIsImVtYWlsIjoidGVzdDJAdGVzdC5jb20iLCJfaWQiOiI1ZWQ2OTIzOGY5MjllYjQzOGM2MjI0YmUifSwiaWF0IjoxNTkxMTI2NjAxLCJleHAiOjE1OTExMzM4MDF9.6KtXEF3-PJrSUQGhWOSWpuLC-_cTF56Ar2Fn3SP0ZZM"
}