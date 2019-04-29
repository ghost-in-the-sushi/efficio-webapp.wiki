# Request
* DELETE `/product/<id>`
* Body: none
* Header: [HeaderAuth](../Common-objects-definitions#HeaderAuth)
* Result: 200
* Errors status: 
  * UNAUTHORISED(400): not logged in
  * PERMISSION_DENIED(401): resource does not belong to user