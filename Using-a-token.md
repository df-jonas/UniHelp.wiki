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