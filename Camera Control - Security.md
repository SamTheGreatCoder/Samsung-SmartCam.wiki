# SmartCam Control Endpoints - Security Settings (security.php)

All submenus only accept `GET`/`PUT` requests, and any other request type returns a `405` error, unless otherwise noted.

## Users submenu

> [!WARNING]
> TO FIX: functionality not yet verified.

> [!NOTE]
> The API ***only*** allows an `Index` of `0`, a forced `UserID` of `admin`, and a `Password` no longer than 15 characters. All three entries are required to be included in a single request.

### `Index` *(User Number)*

**Type** `Integer`

`0`: Only allowed integer

---

### `UserID` *(Username)*

**Type**: `String`

`"admin"`: Only allowed string

---

### `Password`

**Type**: `String`

**Valid Length**: <15 characters

---

### Example `GET` request - *`/stw-cgi-rest/system/users`*

```json
{"Users.0.UserID":"admin","Users.0.Enable":true,"Users.0.VideoProfileAccess":true,"Users.0.AudioInAccess":true,"Users.0.AudioOutAccess":true,"Users.0.Password":"********"}
```

*Unlikely that this output will differ, since only the admin user is permitted, and needs full permissions.*

---

### Example `PUT` request - *`/stw-cgi-rest/system/users`*

```json
{"Index":0,"UserID":"admin","Password":"NewPassword"}
```

*Update the password for the admin account to `NewPassword`.*

---

## SSL submenu

> [!WARNING]
> This function is disabled in the handler. Additionally, using `HTTPSPublic` is commented out, leaving `HTTP` and `HTTPSProprietary` as options.

### `Policy`

**Type**: `String`

`"HTTP"`: HTTP 1.x, no SSL for the web interface

`"HTTPSProprietary"`: HTTP 2.x, using the factory SSL certificate

`"HTTPSPublic"`: HTTP 2.x, ???

### Example `GET` request - *`/stw-cgi-rest/system/ssl`*

```json
```

*Returns a 501 error because the feature is disabled in the factory firmware.*

### Example `PUT` request - *`/stw-cgi-rest/system/ssl`*

```json
```

*Returns a 501 error because the feature is disabled in the factory firmware.*
