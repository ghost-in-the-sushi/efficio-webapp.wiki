# Request
* POST `/logout`
* Body: none
* Header: [Token](../Common-objects-definitions#Token)
* Result: 200
* Errors status: 
  * UNAUTHORISED(200)
    * no session found with this Token
