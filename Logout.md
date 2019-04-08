# Request
* POST `/logout`
* Body: none
* Header: [HeaderAuth](../Common-objects-definitions#HeaderAuth)
* Result: 200
* Errors status: 
  * UNAUTHORISED(500)
    * no session found with this Token
