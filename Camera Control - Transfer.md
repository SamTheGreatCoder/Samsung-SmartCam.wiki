# SmartCam Control Endpoints - Transfer Settings (transfer.php)

All submenus only accept `GET`/`PUT` requests. Any other request type returns a `405` error.

## SMTP submenu

### `AuthNeeded`

**Type**: `Boolean`

`true`: ???

`false`: ???

---

### `Sender`

**Type**: `???`

---

### `Recipient`

**Type**: `String`

**Valid Length**: <127 characters

### `Username`

**Type**: `???`

### `Password`

**Type**: `???`

### `Subject`

**Type**: `???`

### `Body`

**Type**: `???`

### `SSLEnabled`

**Type**: `Boolean`

`true`: ???

`false`: ???

---

### Example `GET` request - `/stw-cgi-rest/transfer/smtp`

```json
```

*???*

### Example `PUT` request - `/stw-cgi-rest/transfer/smtp`

```json
```

*???*

---

## Extra information

Line 328 is commented out in the php file, referencing a case to manage a `subscription`, which seems to be webhook based.

```php
}
    case 'smtp': 
    //case 'subscription': 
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