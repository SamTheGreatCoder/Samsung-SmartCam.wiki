# SmartCam Control Endpoints - Transfer Settings (transfer.php)

All submenus only accept `GET`/`PUT` requests, and any other request type returns a `405` error, unless otherwise noted.

## SMTP submenu

> [!WARNING]
> TO FIX: functionality not yet verified.

> [!NOTE]
> This submenu ***also*** accepts `POST` requests. (It seems to interpret the same as a `PUT` request.)

### `AuthNeeded`

**Type**: `Boolean`

`0`/`False`: Authenticate with the SMTP server annoymously.

`1`/`True`: Authenticate with the SMTP server using `Username`/`Password`.

---

### `Sender` *(the `from` address)*

**Type**: `String`

**Valid Length**: Maximum 127 characters

---

### `Recipient` *(the `to` address)*

**Type**: `String`

**Valid Length**: Maximum 127 characters

---

### `Username` *(to authenticate with the SMTP server)*

**Type**: `String`

---

### `Password` *(to authenticate with the SMTP server)*

**Type**: `String`

---

### `Subject`

**Type**: `String`

---

### `Body`

**Type**: `String`

---

### `SSLEnabled`

**Type**: `Boolean`

`true`: Use SSL with the SMTP server.

`false`: Do not use SSL with the SMTP server.

*Not sure how long SSL will be functional, until the firmware's internal certificates expire, or something else changes.*

---

### Example `GET` request - *`/stw-cgi-rest/transfer/smtp`*

> [!NOTE]
> Newlines were manually inserted to improve readability.

```json
{"Sender":"",
"Recipient":"",
"Server":"smtp.gmail.com",
"Port":465,
"AuthNeeded":true,
"Username":"",
"Password":"",
"Subject":"",
"Body":"",
"SSLEnabled":false,
"SSLPort":465}
```

*Unconfigured SMTP, with defaults filled in for Gmail SMTP access. Not sure how long this will work until certificates expire, or something else changes.*

---

### Example `PUT` request - *`/stw-cgi-rest/transfer/smtp`*

> [!NOTE]
> Newlines were manually inserted to improve readability.

```json
{"Sender":"SNHV6410PN@mylocalemail.tld",
"Recipient":"notifications@mylocalemail.tld",
"Server":"mylocalemail.tld",
"Port":25,
"AuthNeeded":true,
"Username":"SNHV6410PN",
"Password":"SNHV6410PN",
"Subject":"SNH-V6410PN Detected Motion",
"Body":"",
"SSLEnabled":false,
"SSLPort":465}
```

*Changes the SMTP server to `mylocalemail.tld`, enabling authentication with the same `Username`/`Password` of "SNHV6410PN", without using SSL, using the default SMTP port `25`. The subject of the email is `SNH-V6410PN Detected Motion`, with an empty body message, with a "from" email address of `SNHV6410PN@mylocalemail.tld`, sending to `notifications@mylocalemail.tld`.*

---

## Subscription submenu

> [!WARNING]
> This function is disabled in the handler.

> [!NOTE]
> This submenu ***also*** accepts `POST` and `DELETE` requests. `GET` is used for reading the existing configuration, `PUT` to modify an existing entry, `POST` for adding a new entry, and `DELETE` for deleting an existing entry.

### `NotificationURL` *(URL for Webhook)*

**Type**: `String`

**Valid Length**: Maximum 511 characters

### `SubscriptionID` *(Internally used?)*

**Type**: `String`

**Valid Length**: Maximum 511 characters

### `EventType`

**Type**: `Integer`(/`String`?)

`0`: `None` *(??? Not sure what a webhook with no event type is supposed to do)*

`1`: `Motion`

`2`: `Audio`

`3`: `All`

### Example `GET` request - *`/stw-cgi-rest/transfer/subscription`*

```json
```

*Returns a 501 error because the feature is disabled in the factory firmware.*

### Example `PUT` request - `/stw-cgi-rest/transfer/subscription`

```json
```

*Returns a 501 error because the feature is disabled in the factory firmware.*
