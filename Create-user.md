# Request
* POST `/user`
* Body: [ConnectionToken](https://github.com/ghost-in-the-sushi/efficio-server/wiki/Common-objects-definitions#connectiontoken)
* Result: { session_token: String, user_id: String }
* Errors status: 
  * INVALID_PARAMS(412)
    * missing fields or validation of a field failed (see below)
  * USERNAME_TAKEN(406)

# Fields validity
`password` must pass [zxcvbn](https://github.com/dropbox/zxcvbn) with an entropy of 2 minimum.
from Dropbox's repository:

> * 0 # too guessable: risky password. (guesses < 10^3)
> * 1 # very guessable: protection from throttled online attacks. (guesses < 10^6)
> * 2 # somewhat guessable: protection from unthrottled online attacks. (guesses < 10^8)
> * 3 # safely unguessable: moderate protection from offline slow-hash scenario. (guesses < 10^10)
> * 4 # very unguessable: strong protection from offline slow-hash scenario. (guesses >= 10^10)

`email` must pass Django EmailValidator and HTML5 specs.
See https://github.com/Keats/validator/blob/master/validator/src/validation/email.rs

`username` should verify regex `^[a-zA-Z][0-9a-zA-Z_]*`

`username` must be unique, comparison is done lowercase.