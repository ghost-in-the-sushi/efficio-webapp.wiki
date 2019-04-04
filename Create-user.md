# Request
* POST `/user`
* Body: `{ email: string, username: string, password: string }`
* Result: [Token](../Common-objects-definitions#Token)
* Errors status: 
  * INVALID_PARAMS(2)
    * missing fields or validation of a field failed (see below)
  * USERNAME_TAKEN(100)

# Fields validity
`password` must pass [zxcvbn](https://github.com/dropbox/zxcvbn) with an entropy of 2 minimum.

`email` must pass Django EmailValidator and HTML5 specs.
See https://github.com/Keats/validator/blob/master/validator/src/validation/email.rs

`username` should verify regex `^[a-zA-Z][0-9a-zA-Z_]*`