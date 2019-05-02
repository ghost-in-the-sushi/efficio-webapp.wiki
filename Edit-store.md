# Request
* PUT `/store/<id>`
* Body: `{ name: string }`
* Result: 200
* Header: [HeaderAuth](../Common-objects-definitions#HeaderAuth)
  * UNAUTHORISED(401)
    * not logged in
  * PERMISSION_DENIED(403)
    * resource does not belong to user
  * INVALID_PARAMS(412)
    * missing param
