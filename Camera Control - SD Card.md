# SmartCam Control Endpoints - SD Card Settings (sdcard.php)

All submenus only accept `POST` requests, and any other request type returns a `405` error, unless otherwise noted.

## Backup submenu

> [!WARNING]
> TO FIX: functionality not yet verified.

> [!WARNING]
> TO FIX: Not a clue how this works. Might help if I put a microSD card in and let it record some events.

### Example `GET` request - `/stw-cgi-rest/sdcard/backup`

```json
```

*Returned a 405 error. No microSD card, so recording is disabled, and there is no recording database to read from.*
