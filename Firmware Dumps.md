# Firmware Extraction

> [!NOTE]
> Firmware image layouts vary between model families.

## `.tar.gz` firmware archive

> [!NOTE]
> The following model(s) use this firmware scheme:
> SNH-1010, SNH-1011, SNH-1011NV, SNH-C6417BN, SNH-E6110BN, SNH-E6411BN, SNH-E6440BN, SNH-P6410BN, SNH-V6110BN, SNH-V6410PN, SNH-V6414BN, SNH-V6430BN, SNH-V6431BN, SNW-R0210SW, SNH-P6415BN (decrypted), SNH-P6416BN (decrypted), SNH-V6435DN (decrypted)

### `binwalk` on SNH-V6410PN

| DECIMAL | HEXADECIMAL | DESCRIPTION |
| -------- | -------- | -------- |
| 0 | 0x0 | gzip compressed data, operating system: Unix, timestamp: 2018-04-13 01:26:04, total size: 56863760 bytes |

*This firmware image is just a `.tar.gz` archive, which can be opened in any supported file extraction utility.*

---

## Unencrypted firmware image

> [!NOTE]
> The following model(s) use this firmware scheme:
> SNW-R0130BW

### `binwalk` on SNW-R0130BW

| DECIMAL | HEXADECIMAL | DESCRIPTION |
| - | - | - |
| 179358 | 0x2BC9E | SHA256 hash constants, little endian |
| 666654 | 0xA2C1E | gzip compressed data, operating system: Unix, timestamp: 1970-01-01 00:00:00, total size: 412 bytes |
| 667166 | 0xA2E1E | gzip compressed data, operating system: FAT filesystem (MS-DOS, OS/2, NT/Win32, timestamp: 1970-01-01 00:00:00, total size: 967 bytes |
| 668190 | 0xA321E | gzip compressed data, operating system: FAT filesystem (MS-DOS, OS/2, NT/Win32, timestamp: 1970-01-01 00:00:00, total size: 1322 bytes |
| 669726 | 0xA381E | gzip compressed data, operating system: FAT filesystem (MS-DOS, OS/2, NT/Win32, timestamp: 1970-01-01 00:00:00, total size: 611 bytes |
| 670750 | 0xA3C1E | gzip compressed data, operating system: FAT filesystem (MS-DOS, OS/2, NT/Win32, timestamp: 1970-01-01 00:00:00, total size: 617 bytes |
| 671774 | 0xA401E | gzip compressed data, operating system: FAT filesystem (MS-DOS, OS/2, NT/Win32, timestamp: 1970-01-01 00:00:00, total size: 719 bytes |
| 672798 | 0xA441E | gzip compressed data, operating system: Unix, timestamp: 1970-01-01 00:00:00, total size: 15503 bytes |
| 688670 | 0xA821E | gzip compressed data, operating system: FAT filesystem (MS-DOS, OS/2, NT/Win32, timestamp: 1970-01-01 00:00:00, total size: 16669 bytes |
| 705566 | 0xAC41E | JPEG image, total size: 1781 bytes
| 707614 | 0xACC1E | gzip compressed data, operating system: FAT filesystem (MS-DOS, OS/2, NT/Win32, timestamp: 1970-01-01 00:00:00, total size: 1562 bytes |
| 709662 | 0xAD41E | gzip compressed data, operating system: FAT filesystem (MS-DOS, OS/2, NT/Win32, timestamp: 1970-01-01 00:00:00, total size: 1277 bytes |
| 711198 | 0xADA1E | gzip compressed data, operating system: FAT filesystem (MS-DOS, OS/2, NT/Win32, timestamp: 1970-01-01 00:00:00, total size: 5908 bytes |
| 5001268 | 0x4C5034 | CRC32 polynomial table, little endian |
| 5008140 | 0x4C6B0C | CRC32 polynomial table, little endian |
| 5012236 | 0x4C7B0C | CRC32 polynomial table, big endian |
| 5311652 | 0x510CA4 | Copyright text: "COPYRIGHT HANWHA TECHWIN " |

*Despite being a `.tgz` file, it certainly will not open in a standard archive utility.*

---

## Encrypted firmware image

> [!NOTE]
> The following models use this firmware scheme:
> SNH-P6415BN, SNH-P6416BN, SNH-V6435DN, SNS-R0810W

> [!WARNING]
> The SNS-R0810W uses a different encryption method than shown here. Decryption efforts have been unsuccessful so far.

### `binwalk` on SNH-P6416BN

| DECIMAL | HEXADECIMAL | DESCRIPTION |
| - | - | - |
| 0 | 0x0 | OpenSSL encryption, salt: 0x65645F5FD83FCEA4 |

*Despite having a `.tgz` extension, it also will not open in a standard archive utility. `binwalk` is also unable to extract anything in the archive's current state, as it must be decrypted first.*

---

### Decrypting firmware

*Thank you to Matt Brown's article at [Brown Fine Security](https://brownfinesecurity.com/blog/hanwha-firmware-file-decryption), for solving the formula used for the encryption password.*

The encryption password starts with `HTW` (short for `Hanwha Techwin`?), then followed by the capitalized string of the model, including a `-` after the first three characters (model family?).

You can use OpenSSL to perform the decryption:

`openssl aes-256-cbc -d -md md5 -k "HTWSNH-P6416BN" -in snhp6416bn.tgz -out snhp6416bn_decrypted.tgz`

---

### `binwalk` on decrypted SNH-P6416BN

| DECIMAL | HEXADECIMAL | DESCRIPTION |
| - | - | - |
| 0 | 0x0 | gzip compressed data, operating system: Unix, timestamp: 2020-01-21 05:47:26, total size: 46404062 byte |

---

## Download firmware archives

> [!WARNING]
> `samsungsmartcam.com` fails DNS lookups as of 2025/02/06 - this method no longer works.

These *were* publically (last downloaded December 31, 2024) available firmware update archives from the SmartCam servers.

http://www.samsungsmartcam.com/firmware/firmware.xml
(found in `/work/www/htdocs_webon/stw-cgi-rest/system.php`)

Download instructions: 

1. View XML file to find the file name for the model number (use either the one located in this folder or downloading from the URL above)

2. Replace `firmware.xml` in the link to the file name of your choosing

- Example: http://www.samsungsmartcam.com/firmware/snhv6410pn.tgz

## SmartCam firmware update XML file

### 2024/12/31 - `http://www.samsungsmartcam.com/firmware/firmware.xml`

```xml
<?xml version="1.0" encoding="UTF-8" ?> 

<FIRMWARE>
    <MODEL>
        <NAME>SNH-1010N</NAME>
        <MAJOR>1</MAJOR>
        <MINOR>17</MINOR>
        <DATE>140507</DATE>
	<FIRMWARE_FILE>/snh1010.tgz</FIRMWARE_FILE>
    </MODEL>
    <MODEL>
        <NAME>SNH-1011N</NAME>
        <MAJOR>2</MAJOR>
        <MINOR>14</MINOR>
        <DATE>170118</DATE>
	<FIRMWARE_FILE>/snh1011.tgz</FIRMWARE_FILE>
    </MODEL>
    <MODEL>
        <NAME>SNH-1011NV</NAME>
        <MAJOR>2</MAJOR>
        <MINOR>14</MINOR>
        <DATE>170118</DATE>
	<FIRMWARE_FILE>/snh1011nv.tgz</FIRMWARE_FILE>
    </MODEL>
    <MODEL>
        <NAME>SEC-P6410BN</NAME>
        <MAJOR>0</MAJOR>
        <MINOR>17</MINOR>
        <DATE>130722</DATE>
	<FIRMWARE_FILE>/snhp6410bn.tgz</FIRMWARE_FILE>
    </MODEL>
    <MODEL>
        <NAME>SNH-P6410BN</NAME>
        <MAJOR>1</MAJOR>
        <MINOR>12</MINOR>
        <DATE>180413</DATE>
	<FIRMWARE_FILE>/snhp6410bn.tgz</FIRMWARE_FILE>
    </MODEL>
    <MODEL>
        <NAME>SNH-E6110BN</NAME>
        <MAJOR>1</MAJOR>
        <MINOR>00</MINOR>
        <DATE>140916</DATE>
	<FIRMWARE_FILE>/snhe6110bn.tgz</FIRMWARE_FILE>
    </MODEL>
    <MODEL>
        <NAME>SNH-V6110BN</NAME>
        <MAJOR>1</MAJOR>
        <MINOR>07</MINOR>
        <DATE>180413</DATE>
	<FIRMWARE_FILE>/snhv6110bn.tgz</FIRMWARE_FILE>
    </MODEL>
    <MODEL>
        <NAME>SNH-E6411BN</NAME>
        <MAJOR>1</MAJOR>
        <MINOR>06</MINOR>
        <DATE>180413</DATE>
	<FIRMWARE_FILE>/snhe6411bn.tgz</FIRMWARE_FILE>
    </MODEL>
    <MODEL>
        <NAME>SNH-V6414BN</NAME>
        <MAJOR>1</MAJOR>
        <MINOR>16</MINOR>
        <DATE>180413</DATE>
	<FIRMWARE_FILE>/snhv6414bn.tgz</FIRMWARE_FILE>
    </MODEL>
    <MODEL>
        <NAME>SNH-E6440BN</NAME>
        <MAJOR>1</MAJOR>
        <MINOR>07</MINOR>
        <DATE>180413</DATE>
	<FIRMWARE_FILE>/snhe6440bn.tgz</FIRMWARE_FILE>
    </MODEL>
    <MODEL>
        <NAME>SNH-V6410PN</NAME>
        <MAJOR>1</MAJOR>
        <MINOR>18</MINOR>
        <DATE>180413</DATE>
	<FIRMWARE_FILE>/snhv6410pn.tgz</FIRMWARE_FILE>
    </MODEL>
	<MODEL>
        <NAME>SNH-C6417BN</NAME>
        <MAJOR>1</MAJOR>
        <MINOR>06</MINOR>
        <DATE>180413</DATE>
	<FIRMWARE_FILE>/snhc6417bn.tgz</FIRMWARE_FILE>
    </MODEL>
	<MODEL>
        <NAME>SNH-V6430BN</NAME>
        <MAJOR>1</MAJOR>
        <MINOR>04</MINOR>
        <DATE>180413</DATE>
	<FIRMWARE_FILE>/snhv6430bn.tgz</FIRMWARE_FILE>
    </MODEL>
    <MODEL>
        <NAME>SNH-V6431BN</NAME>
        <MAJOR>1</MAJOR>
        <MINOR>04</MINOR>
        <DATE>181120</DATE>
	<FIRMWARE_FILE>/snhv6431bn.tgz</FIRMWARE_FILE>
    </MODEL>
    <MODEL>
        <NAME>SNS-R0810W</NAME>
        <MAJOR>1</MAJOR>
        <MINOR>05</MINOR>
        <DATE>181102</DATE>
	<FIRMWARE_FILE>/snsr0810w.tgz</FIRMWARE_FILE>
    </MODEL>
    <MODEL>
        <NAME>SNW-R0210SW</NAME>
        <MAJOR>1</MAJOR>
        <MINOR>02</MINOR>
        <DATE>170622</DATE>
	<FIRMWARE_FILE>/snwr0210sw.tgz</FIRMWARE_FILE>
    </MODEL>
    <MODEL>
        <NAME>SNW-R0130BW</NAME>
        <MAJOR>1</MAJOR>
        <MINOR>04</MINOR>
        <DATE>171205</DATE>
	<FIRMWARE_FILE>/snwr0130bw.tgz</FIRMWARE_FILE>
    </MODEL>
    <MODEL>
        <NAME>SNH-V6435DN</NAME>
        <MAJOR>1</MAJOR>
        <MINOR>05</MINOR>
        <DATE>200619</DATE>
	<FIRMWARE_FILE>/snhv6435dn.tgz</FIRMWARE_FILE>
    </MODEL>
    <MODEL>
        <NAME>SNH-P6415BN</NAME>
        <MAJOR>1</MAJOR>
        <MINOR>03</MINOR>
        <DATE>200121</DATE>
	<FIRMWARE_FILE>/snhp6415bn.tgz</FIRMWARE_FILE>
    </MODEL>
    <MODEL>
        <NAME>SNH-P6416BN</NAME>
        <MAJOR>1</MAJOR>
        <MINOR>03</MINOR>
        <DATE>200121</DATE>
        <FIRMWARE_FILE>/snhp6416bn.tgz</FIRMWARE_FILE>
    </MODEL>
</FIRMWARE>
```