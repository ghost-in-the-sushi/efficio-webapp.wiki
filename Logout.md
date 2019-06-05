# Request
* POST `/logout`
* Body: none
* Header: [HeaderAuth](../Common-objects-definitions#headerauth)
* Result: 200
* Errors status: 
  * UNAUTHORISED(401)
    * no session found with this Token
