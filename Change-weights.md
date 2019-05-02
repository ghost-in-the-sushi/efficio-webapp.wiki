# Request
* PUT `/sort_weight`
* Body: 
```
{ 
  aisles: [{ id: int, sort_weight: float }, ...], 
  products: [{ id: int, sort_weight: float }, ...] 
}
```
* Header: [HeaderAuth](../Common-objects-definitions#HeaderAuth)
* Result: 200
* Errors status: 
  * UNAUTHORISED(401)
    * not logged in
  * PERMISSION_DENIED(403)
    * resource does not belong to user
  * INVALID_PARAMS(412)
    * missing param

# Note
Body's fields are both optional but at least one of them must be present.