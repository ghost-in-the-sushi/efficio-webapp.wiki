# Request
* GET `/store`
* Body: none
* Header: [HeaderAuth](../Common-objects-definitions#HeaderAuth)
* Result: `{ stores: StoreLight[] }`
* Errors status: 
  * UNAUTHORISED(401)
    * not logged in
