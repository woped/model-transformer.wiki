# General
The security of the transformer is based on Logging & Monitoring and Rate Limiting

## Logging & Monitoring
Currently the basic Logging and Monitoring implementation of Google Cloud Functions is being used.
For each of the Cloud functions these information can be retrieved in the Google Cloud Interface.

## Rate Limiting
As a protection against too many requests a Rate Limiting system is implemented.
Currently 100 requests per 1 hour is being allowed.
### Rate Limiting - dev 
The rate limiting works with a firestore database on the Google Cloud system, which holds an amount of tokens.
Before each transformer request the cloud function "checkTokens" is being called. If there is any token left in the database
the request is being accepted, if not the request is blocked.

