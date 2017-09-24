## Navigation
1. [Obtaining a token](https://github.com/df-jonas/UniHelp/wiki/Tokens#obtaining-a-token)
2. [Using a token](https://github.com/df-jonas/UniHelp/wiki/Tokens#using-a-token)

# Obtaining a token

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

### Response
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
# Using a token
Generally, tokens can be used to perform numerous authenticated actions, and provide the means to rate-limit by user.

To use the API, every call should have following headers present:
- `Accept: application/json`
- `Content-Type: application/json`
- `Authorisation: Bearer APITOKEN`

You can check how to get a token in the wiki "[[Obtaining a token]]".

## Get current user
```
GET api.unihelp.be/user
```
If your headers are configured correctly, you should get something like this:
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