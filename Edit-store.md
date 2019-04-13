# Request
* PUT `/store/{id}`
* Body: `{ name: string }`
* Result: 200
* Header: [HeaderAuth](../Common-objects-definitions#HeaderAuth)
  * UNAUTHORISED(400)
    * not logged in
  * PERMISSION_DENIED(401)
    * resource does not belong to user
  * INVALID_PARAMS(2)
    * missing param
