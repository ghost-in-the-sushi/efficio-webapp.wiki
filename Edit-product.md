# Request
* PUT `/product/<product_id>`
* Body: `{ name: string, quantity: int, unit: enum(Unit(0), Gram(1), Ml(2)), is_done: bool }`
* Header: [HeaderAuth](../Common-objects-definitions#HeaderAuth)
* Result: 200
* Errors status: 
  * UNAUTHORISED(401)
    * not logged in
  * PERMISSION_DENIED(403)
    * resource does not belong to user
  * INVALID_PARAMS(412)
    * missing param

# Body

Each field is optional, at least a field must be present.