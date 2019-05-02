# Request
* POST `/login`
* Body: [Auth](../Common-objects-definitions#Auth)
* Result: [Token](../Common-objects-definitions#Token)
* Errors status: 
  * INVALID_PARAMS(412)
    * missing fields
  * INVALID_USER_OR_PWD(400)