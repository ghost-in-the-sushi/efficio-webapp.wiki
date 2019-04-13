# Request
* PUT `/aisle/<aisle_id>`
* Body: `{ name: string }`
* Header: [HeaderAuth](../Common-objects-definitions#HeaderAuth)
* Result: 200
* Errors status: 
  * UNAUTHORISED(400)
    * not logged in
  * PERMISSION_DENIED(401)
    * resource does not belong to user
  * INVALID_PARAMS(2)
    * missing param
