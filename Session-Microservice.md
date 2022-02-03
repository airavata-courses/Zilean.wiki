The session microservice is mostly used to save user authentication tokens. It keeps track of the user's time-out token and replaces it with a new one when it expires.

## Working 
* create-session API
 > This API will generate access-token for a specific user and store this in the collection session. This is used to keep track of user request logs. 
* logout API
 > Logout API is used to put current user access tokens into the collection to keep track of expired tokens. 
* refresh API
 > Once the user login to the system it will assign one access token to that user for a certain amount of time after that this token will get expire. 
 > So this API is used to keep track of that expired tokens and generate new tokens for users and update it into session collection


## Dependencies 
* Spring boot framework
* MongoDB

## Tech
* Java spring boot framework
* JWT
* REST API
* Database - MongoDB database

## Service Port
port - 5004

## API 
https://documenter.getpostman.com/view/19319161/UVeDuTTk




