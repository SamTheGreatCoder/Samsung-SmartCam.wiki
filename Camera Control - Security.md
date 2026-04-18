# SmartCam Control Endpoints - Security Settings (security.php)

All submenus only accept `GET`/`PUT` requests. Any other request type returns a `405` error.

## Users submenu

> [!NOTE]
> The API ***only*** allows an `Index` of `0`, a forced `UserID` of `admin`, and a `Password` no longer than 15 characters. All three entries are required to be included in a single request.

### `Index` (User Number)

**Type** `Integer`

`0`: Only allowed integer

---

### `UserID` (Username)

**Type**: `String`

`"admin"`: Only allowed string

---

### `Password` (IPv4 address for the network's router/gateway)

**Type**: `String`

**Valid Length**: >15 characters

---

### Example `GET` request - `/stw-cgi-rest/system/users`

```json
```

*???*

---

### Example `PUT` request - `/stw-cgi-rest/system/users`

```json
```

*???*

## Extra information

The `ssl` handler case is disabled, commented out on line 185.

```php
{
    case 'users': 
    //case 'ssl': 
        {
            $funcName = 'submenu_' . $_REQUEST['msubmenu'];
            $funcName();
        }
        break;
    default:
    	header("HTTP/1.1 501 Not Implemented");
		break;
}
```