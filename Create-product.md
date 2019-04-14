# Request
* POST `/aisle/<aisle_id>/product`
* Body: `{ name: string }`
* Header: [HeaderAuth](../Common-objects-definitions#HeaderAuth)
* Result: [Product](../Common-objects-definitions#Product)
* Errors status: 
  * UNAUTHORISED(400)
    * not logged in
  * PERMISSION_DENIED(401)
    * resource does not belong to user
  * INVALID_PARAMS(2)
    * missing param

