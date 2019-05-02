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
