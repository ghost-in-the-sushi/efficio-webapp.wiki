# Request
* POST `/store/<store_id>/aisle`
* Body: `{ name: string }`
* Header: [HeaderAuth](../Common-objects-definitions#HeaderAuth)
* Result: [Aisle](../Common-objects-definitions#Aisle)
* Errors status: 
  * UNAUTHORISED(401)
    * not logged in
  * INVALID_PARAMS(412)
    * missing parameter

# Note 
The creation of an aisle will affect a weight being `<max weight present in the store> + 1` => need to sort UI on response