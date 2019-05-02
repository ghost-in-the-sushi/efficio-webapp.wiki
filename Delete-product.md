# Request
* DELETE `/product/<id>`
* Body: none
* Header: [HeaderAuth](../Common-objects-definitions#HeaderAuth)
* Result: 200
* Errors status: 
  * UNAUTHORISED(401): not logged in
  * PERMISSION_DENIED(403): resource does not belong to user