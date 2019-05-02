# Request
* POST `/aisle/<aisle_id>/product`
* Body: `{ name: string }`
* Header: [HeaderAuth](../Common-objects-definitions#HeaderAuth)
* Result: [Product](../Common-objects-definitions#Product)
* Errors status: 
  * UNAUTHORISED(401)
    * not logged in
  * PERMISSION_DENIED(403)
    * resource does not belong to user
  * INVALID_PARAMS(412)
    * missing param

# Note
The creation of a product will affect a weight being `<max weight present in the aisle> + 1` => need to sort UI on response