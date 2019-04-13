# Request
* POST `/store/<store_id>/aisle`
* Body: `{ name: string }`
* Header: [HeaderAuth](../Common-objects-definitions#HeaderAuth)
* Result: [Aisle](../Common-objects-definitions#Aisle)
* Errors status: 
  * UNAUTHORISED(400)
    * not logged in
  * INVALID_PARAMS(2)
    * missing parameter
