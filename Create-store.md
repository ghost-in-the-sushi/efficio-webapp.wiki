# Request
* POST `/store`
* Body: `{ name: string }`
* Header: [HeaderAuth](../Common-objects-definitions#HeaderAuth)
* Result: `{ store_id: int }`
* Errors status: 
  * UNAUTHORISED(401)
    * not logged in

