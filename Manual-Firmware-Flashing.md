# Manual Firmware Flashing

This guide explains how to manually flash firmware to A-Dash devices. This is typically only needed when:
- Recovering a device with corrupted firmware
- Updating from a very old firmware version with a different partition layout
- The OTA update feature is not working

## Prerequisites

- A-Dash Studio installed (contains the firmware binaries)
- USB cable to connect the device to your computer

## Firmware Files Location

After installing A-Dash Studio, firmware files are located at:

```
C:\Program Files\A-Dash Studio\firmware\display\waveshare-esp32s3-5b
```

| File | Flash Address | Description |
|------|---------------|-------------|
| `bootloader.bin` | 0x0 | ESP32 bootloader |
| `partition-table.bin` | 0x8000 | Partition layout |
| `app.bin` | 0x10000 | Application firmware |

## Method 1: Web-Based Flashing (Recommended) 

The easiest way to flash is using the ESP Web Flasher:

1. Update your Studio and open https://esptool.spacehuhn.com/ in Chrome, Edge, or Opera

2. Connect your device via USB and put it into boot mode: hold the boot button closest to the usb port, then press the reset button furthest from the usb port. You should see a black screen.

3. Click **Connect** and select the device's COM port

4. Add the firmware files with their flash addresses:
   - Click **Add File**, set address to `0x0`, select `bootloader.bin`
   - Click **Add File**, set address to `0x8000`, select `partition-table.bin`
   - Click **Add File**, set address to `0x10000`, select `app.bin`
   - delete any other entries

5. Click **Program** to start flashing

6. Wait for the process to complete, then disconnect and reboot the device

## Method 2: SD Card Flashing (OTA Update)

For devices that can still boot but need a firmware update:

1. Remove the SD card from the device

2. Insert the SD card into your computer
   - The SD card must be FAT32 formatted

3. Copy `app.bin` from the firmware folder to the SD card root

4. Rename the file to `fwupdate.bin`

5. Insert the SD card back into the device

6. Reboot the device - the update will apply automatically

**Note:** This method only updates the application firmware. If you need to update the bootloader or partition table, use Method 1 or 2.

## Troubleshooting

### Device not detected
- Try a different USB cable (some cables are charge-only)
- Try a different USB port
- Install CP210x or CH340 drivers if needed

### Flash failed
- Hold the BOOT button while connecting USB, then release
- Try a lower baud rate (e.g., 115200 instead of 921600)
- Ensure no other application is using the COM port

### Device won't boot after flashing
- Verify you used the correct firmware for your device type
- Re-flash all three files (bootloader, partition table, and app)
