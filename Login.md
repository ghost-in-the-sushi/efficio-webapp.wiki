# Request
* POST `/login`
* Body: [Auth](../Common-objects-definitions#Auth)
* Result: [ConnectionToken](https://github.com/ghost-in-the-sushi/efficio-server/wiki/Common-objects-definitions#connectiontoken)
* Errors status: 
  * INVALID_PARAMS(412)
    * missing fields
  * INVALID_USER_OR_PWD(400)