## Obtaining a token 
All API calls are authenticated through an API-token. To obtain a token, you should do one of the following:

### Register a new account
```
POST api.unihelp.be/register
```

You should note that:
- emails must be unique
- body must contain following params:
  - ``@param first_name``
  - ``@param last_name``
  - ``@param email (correct format)``
  - ``@param birthdate (YYYY-MM-DD)``
  - ``@param password``
  - ``@param password_confirmation``


### Login
```
POST api.unihelp.be/login
```

You should note that:
- email must be registered
- body must contain following params:
  - ``@param email (correct format)``
  - ``@param password``

## Response
In both cases, the response should be the following:
```
{
    "id": 10001,
    "first_name": "John",
    "last_name": "Doe",
    "birthdate": "1970-01-01 00:00:00",
    "email": "john.doe@example.com",
    "api_token": "..."
}
```