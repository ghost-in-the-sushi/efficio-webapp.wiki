# Request
* GET `/store/<store_id>`
* Body: none
* Header: [HeaderAuth](../Common-objects-definitions#HeaderAuth)
* Result: [Store](../Common-objects-definitions#Store)
* Errors status: 
  * UNAUTHORISED(400)
    * not logged in
  * PERMISSION_DENIED(401)
    * resource does not belong to user