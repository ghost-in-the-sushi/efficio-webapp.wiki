# Request
* POST `/user`
* Body: `{ email: string, username: string, password: string }`
* Result: [Token](../Common-objects-definitions#Token)
* Errors status: 
  * INVALID_PARAMS(2)
    * missing fields or validation of a field failed (see below)
  * USERNAME_TAKEN(100)

# Fields validity
A password must be:
* At least 8 chars, no max
* At least a number
* At least a letter
* At least a special char from `_!#?%&+-*/=@()[]<>"'.:;,~`

An email must be:
TODO