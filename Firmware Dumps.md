# Firmware Extraction

> [!NOTE]
> Firmware layouts vary greatly between model families. In spite of this, some models may seem identical.

## Using `binwalk`

```
$ > binwalk snhv6435dn.tgz
```

> [!NOTE]
> Replace `snhv6435dn.tgz` with the appropiate filename.

## `binwalk` on SNH-V6410PN

| DECIMAL | HEXADECIMAL | DESCRIPTION |
| -------- | -------- | -------- |
| 0 | 0x0 | gzip compressed data, operating system: Unix, timestamp: 2018-04-13 01:26:04, total size: 56863760 bytes |

*This firmware image is just a `.tar.gz` archive, which can be opened in any supported file extraction utility.*

## `binwalk` on SNW-R0130BW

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

*Despite being a `.tgz` file, based on this format, it certainly will not open in a standard archive utility.*

### (Tested on a SNH-V6410PN)

### Linux:
1. Setup python virtual environment for ubi_reader
- ``python3 -m venv ./ubi_reader-venv``
- ``source ./ubi_reader-venv/bin/activate``
- ``pip install ubi-reader``
2. Use `ubi-reader` to extract the root filesystem from the `ubifs` image (run inside the directory for the extracted firmware image)
- ``ubireader_extract_files ./ubifs``
3. Extracted root file system is in `./ubifs-root/(numbers)/rootfs`
- `(numbers)` varies depending on the firmware image, it is not a variable
### Windows:


## Download yourself (website fails DNS lookup as of 2/6/25 - this method no longer works):

While not officially "dumps" these were publically (last downloaded December 31, 2024) available firmware update archives from the SmartCam servers.

http://www.samsungsmartcam.com/firmware/firmware.xml
(found in `/work/www/htdocs_webon/stw-cgi-rest/system.php`)

Download instructions: 
1. View XML file to find the file name for the model number (use either the one located in this folder or downloading from the URL above)
2. Replace `firmware.xml` in the link to the file name of your choosing
- Example: http://www.samsungsmartcam.com/firmware/snhv6410pn.tgz

## Credits

Thank you to Matt Brown's [existing article](https://brownfinesecurity.com/blog/hanwha-firmware-file-decryption), where the scheme for the firmware password for these Hanwha Wisenet cameras was figured out.