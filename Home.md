# User Manual

A-Dash Studio is a Windows desktop application for designing and deploying custom dashboards to A-Dash display devices. It provides a WYSIWYG editor where you can build multi-page layouts, bind live CAN signals to widgets, define value transformations, and deploy directly to your screen over USB.

## Table of Contents

1. [Supported Hardware](#supported-hardware)
2. [Hardware Assembly](#hardware-assembly)
3. [Installation](#installation)
4. [Connecting Your Device](#connecting-your-device)
5. [The Editor Interface](#the-editor-interface)
6. [Creating a Project](#creating-a-project)
7. [Working with Pages](#working-with-pages)
8. [Adding and Configuring Widgets](#adding-and-configuring-widgets)
9. [Device Instances and CAN Signals](#device-instances-and-can-signals)
10. [Custom Sensor Definitions](#custom-sensor-definitions)
11. [Transformations](#transformations)
12. [Color Management](#color-management)
13. [Boot Screen Image](#boot-screen-image)
14. [Transferring to Your Screen](#transferring-to-your-screen)
15. [Updating Firmware](#updating-firmware)
16. [Device Configuration](#device-configuration)
17. [On-Screen Menu](#on-screen-menu)
18. [Signal Simulation](#signal-simulation)
19. [Live Simulation (Assetto Corsa)](#live-simulation-assetto-corsa)
20. [CAN Logs ⚠️ Pre-release](#can-logs)
21. [Licensing](#licensing)
22. [Experimental Features](#experimental-features)

---

## Supported Hardware

| Device | Display | Chipset | Status |
|--------|---------|---------|--------|
| **Waveshare ESP32-S3 5"** (`A-DASH-5B`) | 5", 800×480 | ESP32-S3 | Released |
| **Waveshare ESP32-P4 7"** (`A-DASH-P4-7B`) | 7", 1024×600 | ESP32-P4 | Experimental (⚠️ pre-release) |
| **Waveshare ESP32-P4 10.1"** (`A-DASH-P4`) | 10.1", 1280×800 | ESP32-P4 | Experimental |

Experimental devices require enabling experimental features before their options appear in Studio. See [Experimental Features](#experimental-features).

---

## Hardware Assembly

<img width="200" height="190" alt="image" src="https://github.com/user-attachments/assets/b1637fce-8bb6-4bdd-a3f0-10a70ee6a9ca" />

Wire the display using the four-pin connector:

1. **12V** — ideally switched with the ignition
2. **CAN High**
3. **CAN Low**
4. **Ground**

Inside the case there is a DIP switch to enable or disable the 120 Ω CAN termination resistor. Termination is enabled by default.

---

## Installation

Download the latest installer from the [Releases page](https://github.com/mrpatpat/a-dash-repo/releases) and run the setup wizard.

### USB Driver

A-Dash devices use the **CH343P** USB-to-serial chip, which requires a driver not included with Windows. Install it before connecting your device:

[https://www.wch-ic.com/downloads/CH343SER_ZIP.html](https://www.wch-ic.com/downloads/CH343SER_ZIP.html)

Without this driver the device will not appear as a COM port.

Firmware binaries are installed to:

```
C:\Program Files\A-Dash Studio\firmware\
```

---

## Connecting Your Device

1. Connect the device to your PC with a data-capable USB cable.
2. Launch A-Dash Studio.
3. Studio automatically detects and connects to the device. The status bar shows **Trying [port]…** while scanning. Once identified, the device name and firmware version appear.
4. If auto-discovery does not connect, select the COM port from the dropdown in the status bar and click **Connect** manually.

Once connected you can transfer dashboards, stream logs, update firmware, and read/write device configuration.

### Auto-Discovery ⚠️ Pre-release (0.30.0.71)

> ⚠️ **This feature is available in pre-release only (0.30.0.71+).**

Studio automatically discovers and connects to A-Dash devices without requiring manual port selection:

- **On launch:** Studio tries the last successfully connected COM port immediately. If the device is found, it connects and shows the device name in the status bar.
- **On plug-in:** When a new COM port appears (device plugged in), Studio tries to connect to it automatically.
- **Status messages:** The device indicator shows **Trying [port]…** during an attempt and **Please connect a device** if no device is found.
- **Manual override:** You can always select a specific COM port from the dropdown and click **Connect** to override auto-discovery.
- **After disconnect:** If you click **Disconnect**, Studio does not auto-reconnect to that port until the device is unplugged and reconnected.

### Auto-Reconnection

If the device disconnects unexpectedly (e.g. cable pulled), Studio detects the port disappearance and returns to the idle state. When the device is plugged back in, the new port is detected and Studio reconnects automatically (see [Auto-Discovery](#auto-discovery) above).

### Troubleshooting Connection Issues

**Device not detected:**
- Use a data-capable USB cable (not charge-only).
- Try a different USB port or computer.
- Ensure the **CH343P driver** is installed (see [Installation](#installation)).
- Open **Device Manager → Ports (COM & LPT)**. If a yellow warning triangle appears, right-click the device and select **Update driver**.

**COM port busy / "in use" error:**
- Close any other application using the port (serial terminals, IDE monitors, other flashers).

**Device detected but Studio can't communicate:**
- The firmware may be too old. Update it via [Manual Firmware Flashing](#manual-firmware-flashing).

**Firmware version mismatch warning:** If the connected display firmware version does not match the Studio version, a warning dialog appears. Click **Update Display** to start an OTA firmware update immediately, or **Dismiss** to continue. Some features may not work correctly until the firmware is updated.

**General reset:** Unplug the USB cable, wait 5 seconds, and reconnect.

---

## The Editor Interface

```
┌─────────────────────────────────────────────────────────────┐
│                        Menu Bar                             │
├──────────────┬──────────────────────────────┬───────────────┤
│  Left        │                              │               │
│  Sidebar     │        Preview Canvas        │   Inspector   │
│  Accordion   │        (center top)          │   Panel       │
│  (left)      │                              │   (right)     │
│  • Pages     ├──────────────────────────────┤               │
│  • Colors    │      Widget Toolbox          │               │
│  • CAN Dev.  │      (center bottom)         │               │
│  • Transf.   │                              │               │
│  • Images    │                              │               │
├─────────────────────────────────────────────────────────────┤
│                       Status Bar                            │
└─────────────────────────────────────────────────────────────┘
```

| Area | Description |
|------|-------------|
| **Menu Bar** | File, Edit, and Help actions |
| **Preview Canvas** | Live preview at device resolution. Click to select, drag to reposition. Supports mouse wheel scrolling for oversized content. Mirrored to a connected screen in real time. |
| **Widget Toolbox** | Drag widgets from here onto the canvas to add them |
| **Left Sidebar Accordion** | Collapsible sections on the left: **Pages**, **Colors**, **CAN Devices**, **Transformations**, and **Images**. Click a section header to expand it; the previously expanded section collapses automatically. |
| **Inspector** | Properties of the selected widget. Changes apply immediately. |
| **Status Bar** | COM port selector, device indicator, Logs, Configure, and Transfer to Screen buttons |

### Left Sidebar Accordion

The left sidebar uses an accordion layout with five sections. Click a section header to expand it:

| Section | Description |
|---------|-------------|
| **Pages** | Lists all pages. Use **+** to add, trash to delete, arrows to reorder, copy icon to duplicate. |
| **Colors** | Named color assets used by widgets. Add, edit, duplicate, or delete colors. |
| **CAN Devices** | Manage CAN device instances linked to the project. |
| **Transformations** | Manage value transformation rules. |
| **Images** | Manage images used in the project (e.g. boot screen). |

### Menu Bar Reference

| Menu | Item | Action |
|------|------|--------|
| File | New | Create a blank project |
| File | Open | Open a `.dui` project file |
| File | Save / Save As | Save the project |
| Edit | Custom CAN | Load a custom CAN protocol |
| Help | About | Version information |
| Help | Updates | Check for updates; enable experimental features |
| Help | License | Enter or view license key |
| Help | Support | Open support resources |

---

## Creating a Project

1. Click **File → New**.
2. Save the project with **File → Save As** to create a `.dui` file.

Projects are JSON files with the `.dui` (Dashboard UI) extension.

---

## Working with Pages

Each page is a full-screen layout. Users navigate between pages on the device.

| Action | How |
|--------|-----|
| Add page | **+** in Page Manager |
| Switch page | Click the page name |
| Set background color | Select page, use the color picker |
| Delete page | Select page, click trash icon (cannot delete the last page) |
| Duplicate page | Click the copy icon next to the page name |
| Reorder pages | Use the **▲** / **▼** arrows next to the page name |

Page order in the Page Manager determines navigation order on the device.

> **Tip:** New pages automatically inherit the background color of the currently active page, so you don't need to re-apply your color scheme after adding a page.

---

## Adding and Configuring Widgets

### Widget Types

| Widget | Description | Signal |
|--------|-------------|--------|
| **Static Label** | Fixed text | No |
| **Signal Label** | Live CAN value with optional unit | Yes |
| **Bar Gauge** | Horizontal or vertical bar | Yes |
| **Round Gauge** | 270° arc gauge *(experimental)* | Yes |
| **Indicator** | Icon with signal-driven color | Yes |
| **LED Strip** | Row of LEDs, fills proportionally | Yes |
| **Action Button** | Sends a CAN command or navigates to a page | No |
| **Static Scale** | Tick-mark reference scale | No |
| **Group** | Container that holds and organises other widgets | No |

Drag a widget from the **Widget Toolbox** onto the **Preview Canvas** to add it. Select it to edit its properties in the **Inspector**.

### Common Properties

| Property | Description |
|----------|-------------|
| **X / Y** | Position in pixels |
| **Width / Height** | Size in pixels |
| **Z-Order** | Render depth (higher = in front) |

### Locking Widgets

To prevent a widget from being accidentally moved or resized on the canvas, use the **Lock** feature:

1. Select the widget.
2. In the **LOCK** section of the Inspector, click **Lock Position & Size**.

When locked, the button turns orange and the widget's selection outline changes from blue to orange. The widget cannot be dragged or resized with the mouse, but its position and size can still be changed through the **POSITION** and **SIZE** input fields in the Inspector.

Click the button again to unlock the widget.

### Static Label

| Property | Description |
|----------|-------------|
| **Text** | Text to display |
| **Font Size** | Size in points |
| **Color** | Color asset |
| **Horizontal / Vertical Align** | Text alignment |

Text widgets use the **JetBrains Mono** monospaced font, which prevents horizontal jitter on rapidly-changing values.

### Signal Label

Inherits Static Label properties, plus:

| Property | Description |
|----------|-------------|
| **Signal** | CAN signal to display |
| **Transformation** | Value transformation to apply |
| **Show Unit** | Show or hide the unit suffix |
| **Decimal Places** | Number of decimal places |
| **Sections** | Value-range color rules |

### Bar Gauge

| Property | Description |
|----------|-------------|
| **Signal** | CAN signal to visualize |
| **Transformation** | Value transformation to apply |
| **Min / Max Value** | Value range (−100,000 to +100,000) |
| **Bar Color** | Color of the filled portion |
| **Background Color** | Color of the unfilled portion |
| **Sections** | Value-range color rules |

### Round Gauge *(experimental)*

Displays a value as a 270° arc. Same properties as Bar Gauge, plus:

| Property | Description |
|----------|-------------|
| **Arc Color** | Color of the filled arc |
| **Show Labels** | Show min/max labels at arc endpoints |

> The arc is display-only. Touching or tapping the arc on the device screen does not change the value.

### LED Strip

A row of LEDs that fill left-to-right proportionally between min and max.

| Property | Description |
|----------|-------------|
| **Signal** | CAN signal to visualize |
| **Transformation** | Value transformation to apply |
| **Min / Max Value** | Value range |
| **LED Count** | Number of LEDs (1–60) |
| **Default Color** | Color when no section matches |
| **Background Color** | Color of unlit (inactive) LEDs ⚠️ Pre-release only |
| **Sections** | Value-range color rules (max 8) |

> ⚠️ **Pre-release feature (0.30.0.65):** The **Background Color** property is available in pre-release only. It lets you choose the color of unlit LEDs instead of the previous fixed dark gray.

Example configurations:

| Use Case | Min | Max | Sections |
|----------|-----|-----|----------|
| Fuel level (%) | 0 | 100 | 0–20 Red (flicker), 20–100 Green |
| Engine load (%) | 0 | 100 | 0–70 Green, 70–90 Yellow, 90–100 Red |
| Boost (bar) | 0 | 3 | 0–1 Blue, 1–2 Green, 2–3 Red |

### Indicator

Displays an icon that changes color based on a signal value.

| Property | Description |
|----------|-------------|
| **Icon** | Icon from the built-in library, or *None* for a plain square |
| **Font Size** | Icon size in pixels (10–148) |
| **Default Color** | Color when no section matches |
| **Background Color** | Widget background color |
| **Signal** | CAN signal driving color changes |
| **Transformation** | Value transformation to apply |
| **Sections** | Value-range color rules |

Available icons include: arrows, warning triangle, alert circle, check, ban, car, cog, wrench, bolt, gas pump, thermometer, battery levels, power, bell, tachometer, Bluetooth, Wi-Fi, SD card, checkered flag, clock, snowflake, sun, lightbulb, oil can.

**Example — blinking turn signal:** Icon: *Caret Right*, Section: 1–100 → Orange with 500 ms flicker. The icon flickers orange when the signal is active, otherwise shows the default color.

#### Indicator Tap Actions

By default, tapping an indicator cycles to the next page. Optionally configure a custom action in the **ACTION** section of the Inspector:

| Property | Description |
|----------|-------------|
| **Action Type** | *None* (default page cycle), *CAN Action*, or *Screen Action* |
| **Device** | *(CAN Action)* Device instance for the action |
| **Action** | The specific action to trigger |
| **Target Page** | *(Screen Action → Go to Page)* Page to navigate to |

### Action Button

| Property | Description |
|----------|-------------|
| **Text** | Button label |
| **Font Size** | Size in points |
| **Action Type** | *CAN Command* or *Page Navigate* |
| **Target** | Signal to send, or page to navigate to |

### Static Scale

| Property | Description |
|----------|-------------|
| **Tick Count** | Number of tick marks |
| **Custom Labels** | Optional text at tick positions |
| **Tick Color** | Color asset |

### Group

A **Group** is a container widget that holds other widgets. Widgets dropped onto a group are repositioned relative to it and move with it when the group is dragged.

**Adding children:** Drag any non-Group widget from the Widget Toolbox or from the canvas and drop it onto an existing Group. The group highlights with a blue border while a compatible widget is dragged over it.

**Selecting children:** Click inside a group to select the child widget at that position. The Inspector updates to show the child's properties and a **GROUP** section shows the parent group's header for context.

**Repositioning children:** Drag a selected child within the group to reposition it. Children are always positioned relative to the group's top-left corner.

**Removing a child:** Select a child widget inside a group and click **Ungroup Widget** in the Inspector to release it back to the page canvas at the same absolute position.

> **Note:** Nested groups are not supported. Group children cannot be multi-selected.

#### Group Properties

| Property | Description |
|----------|-------------|
| **X / Y** | Position of the group on the canvas |
| **Width / Height** | Size of the group container (10–1920 × 10–1080 px) |

#### Group Layout

The **LAYOUT** section in the Inspector controls how children are arranged inside the group.

| Setting | Description |
|---------|-------------|
| **Arrange Children** | *Absolute* — children placed manually at stored X/Y coordinates. *Row* — children laid out horizontally. *Column* — children laid out vertically. |
| **Justify (main axis)** | *(Row/Column only)* Alignment along the primary axis: Start, End, Center, Space Evenly, Space Around, Space Between |
| **Align (cross axis)** | *(Row/Column only)* Alignment along the secondary axis: Start, End, Center |
| **Gap** | *(Row/Column only)* Spacing between children in pixels (0–200) |
| **Padding** | *(Row/Column only)* Inset from the group border applied to all children (0–200 px) |

#### Group Appearance

| Property | Description |
|----------|-------------|
| **Background Color** | Fill color of the group container (uses a named color asset) |
| **Border Color** | Color of the group border (uses a named color asset) |
| **Border Width** | Border thickness in pixels (0 = no border, max 20) |
| **Border Radius** | Corner rounding in pixels (0–100) |

### Keyboard Shortcuts

With a widget selected on the canvas:

| Shortcut | Action |
|----------|--------|
| **Ctrl+C** | Copy widget |
| **Ctrl+V** | Paste widget (offset by 10 px) |
| **Delete** | Delete widget |

Shortcuts are disabled when a text field in the Inspector has focus.

### Color Sections

Sections change a widget's color dynamically based on the signal value. In the Inspector, scroll to **Sections** and click **Add Section**. Set the **Min Value**, **Max Value**, and **Color** for the range. Optionally enable **Flicker** and set the flash rate (50–1000 ms).

Sections are evaluated after transformation and before display formatting.

---

## Device Instances and CAN Signals

A **Device Instance** links a CAN device to your project. You can have multiple instances (e.g. one for the engine ECU, one for the PDM).

### Adding a Device Instance

1. Click **Edit → Device Instances**.
2. Click **Add**, choose a **Device Definition**, enter an **Instance Name**, and optionally set a **Base CAN ID** offset.
3. Click **Save**.

### Supported CAN Protocols

| Protocol | Description |
|----------|-------------|
| `generic_obd2` | OBD-II over ISO-TP (ISO 15765-2) — supports multi-frame UDS/OBD2 responses ⚠️ Pre-release (0.30.0.71+) |
| `ecumaster_emublack` | ECUmaster EMU Black |
| `maxxecu` | MaxxECU |
| `megasquirt` | MegaSquirt |
| `pc_simulators` | Assetto Corsa / rFactor telemetry |
| `bmw_e46` | BMW E46 |
| `bmw_e8x_e9x_k-can1` | BMW E90/E91/E92/E93 K-CAN1 |
| `vw_mqb` | Volkswagen Group MQB platform (Golf 7+, Passat B8, Tiguan, etc.) |
| `vw_pq` | Volkswagen Group PQ platform (Golf 5/6, Passat B6/B7, etc.) |
| `hardwireelectronics_pdm` | Hardwire Electronics PDM |
| `adash_can_io_extender` | A-Dash CAN I/O Extender |

> ⚠️ **Pre-release feature (0.30.0.71+):** The `generic_obd2` protocol now uses proper **ISO-TP (ISO 15765-2)** framing. This improves compatibility with ECUs that require multi-frame OBD2/UDS responses and resolves issues where some OBD2 signals were not decoded correctly.

### Custom CAN Protocol

1. Click **Edit → Custom CAN**.
2. Either enter signals manually or click **Import DBC** to import a `.dbc` file.
3. Assign a **Device Name**, then click **Save**.

The definition is saved to `%APPDATA%\A-Dash Studio\userdata\definitions\` and survives Studio updates. DBC import supports: message IDs, signal names, start bit, bit length, byte order, signedness, scale, offset, and unit.

#### Big-Endian (Motorola) Signal Support

DBC files that use **Motorola (big-endian) byte order** are fully supported. Studio correctly converts the CANdb++ bit position notation (bit 7 = MSB within a byte) to the internal format used by the firmware. If you previously observed incorrect decoded values for big-endian signals from a DBC import, re-import the file in v0.29.1.0 to apply the corrected conversion.

### Binding a Signal to a Widget

1. Select a signal-capable widget on the canvas.
2. In the Inspector, click the **Signal** picker.
3. Choose a **Device Instance**, then a **Signal**, and click **Select**.

A descriptive info line appears below the signal dropdown showing the signal's bit width, signedness, unit, scale, and polling interval (e.g. `8-bit unsigned | km/h | x0.5 | polled 100ms`). Use the **Filter signals** field to search by name.

---

## Custom Sensor Definitions

If your sensor is not in the built-in library, define it yourself:

1. Open **Edit → Transformations**, create or edit a **Lookup Table** transformation, and click **Sensor Library → New Sensor**.
2. Enter a name, manufacturer, and optional part number.
3. Select the sensor type (NTC/PTC), value unit, and curve method:

| Method | Description |
|--------|-------------|
| **Table** | Manual resistance-vs-value data points |
| **Beta Equation** | NTC curve from R₀, T₀, and β |
| **Steinhart-Hart** | Curve from coefficients A, B, C |

4. Set the **Pull Resistor** value and **Circuit Type** (pull-up or pull-down).
5. Click **Save**.

Sensors are stored in `%APPDATA%\A-Dash Studio\userdata\sensors\` and survive Studio updates.

---

## Transformations

A transformation converts a raw CAN signal value into a display value in two stages:

1. **Numeric Processing** — converts the raw integer to an engineering value
2. **Display Formatting** — converts the engineering value to a display string

### Creating a Transformation

Click **Edit → Transformations → Add**, give it a name, configure both stages, and click **Save**. Assign it to a widget via the **Transformation** picker in the Inspector.

### Numeric Processing

| Type | Description |
|------|-------------|
| **Pass-through** | Raw value used as-is |
| **Linear** | `output = raw × factor + offset` |
| **Lookup Table** | Interpolated table of (input, output) pairs |

### Display Formatting

| Type | Description | Example |
|------|-------------|---------|
| **Simple Unit** | Append a unit string | `3500 RPM` |
| **Discrete** | Map integers to text labels | `0 → "Neutral"` |
| **DateTime** | Format a UNIX timestamp | `14:32:45` |

---

## Color Management

Colors are named assets referenced by widgets. Changing a color updates all widgets that use it.

- **Add:** Click **Add Color** in the **Colors** section of the sidebar, enter a name and pick a color, click **Save**.
- **Edit:** Click a color swatch, change the name or value, save.
- **Duplicate:** Click the copy icon next to a color swatch to create a copy with a unique name. Duplicate names are not allowed — Studio appends a suffix automatically.
- **Delete:** Select and click the trash icon. Colors in use cannot be deleted.

### Color Edit Dialog

When adding or editing a color, the color edit dialog provides:

| Control | Description |
|---------|-------------|
| **Color picker** | Choose the hue and saturation visually |
| **Brightness slider** | Adjust the brightness (lightness) of the selected color independently |
| **Name field** | Unique name for the color asset |

---

## Boot Screen Image

A custom image can be shown while the dashboard loads. By default the A-Dash logo is displayed.

1. Click **Boot Image** in the menu bar.
2. Select a PNG, JPG, or BMP image.
3. Studio scales it to fit 1024×600 (aspect-preserved, no upscaling) and converts to RGB565.
4. The image is embedded in the `.dui` file and transferred with the dashboard.

> For best results use a 1024×600 source image.

---

## Transferring to Your Screen

1. Ensure the device is connected in the status bar.
2. Click **Transfer to Screen** (requires an active license).
3. A progress dialog shows transfer speed and estimated time.
4. The device reboots automatically and displays the new dashboard.

---

## Updating Firmware

### OTA Update (Recommended)

1. Click **OTA Update** in the menu bar.
2. Browse to the firmware `.bin` file.
3. The device reboots and applies the update. The previous firmware is kept as a fallback.

### Flash Firmware (Full Re-flash)

Use this to recover from corrupted firmware or a partition layout change.

1. Click **Flash FW** in the menu bar and select your device model.
2. Studio downloads the latest firmware if needed and flashes automatically.

> The P4 7" and P4 10.1" options require experimental features enabled. See [Experimental Features](#experimental-features).

### Checking for Updates and Browsing Versions

Open **Help → Updates** to check for new Studio releases. The dialog shows your current version, the latest available version, and a **Download & Install** button.

To install an older version (e.g. to downgrade after a regression), click **Browse older versions…**. A dropdown lists all published releases. Select the desired version and click **Download & Install** — Studio opens the release page in your browser so you can download and run the installer.

### Manual Firmware Flashing

Use this when OTA is not working or the device cannot boot.

Firmware files are at:

```
C:\Program Files\A-Dash Studio\firmware\display\waveshare-esp32s3-5b
```

| File | Address | Description |
|------|---------|-------------|
| `bootloader.bin` | `0x0` | Bootloader |
| `partition-table.bin` | `0x8000` | Partition layout |
| `app.bin` | `0x10000` | Application firmware |

**Entering boot mode:** Hold the boot button (closest to the USB port), press and release the reset button (furthest from USB), then release the boot button. The screen goes black.

#### Method 1: Web Flasher (Recommended)

1. Open <https://esptool.spacehuhn.com/> in Chrome, Edge, or Opera.
2. Put the device into boot mode (see above), then click **Connect** and select the COM port.
3. Add each firmware file with its address (delete any pre-filled entries).
4. Click **Program** and wait for completion, then reboot the device.

#### Method 2: SD Card

For devices that can still boot:

1. Copy `app.bin` to the root of a FAT32-formatted SD card and rename it to `fwupdate.bin`.
2. Insert the card and reboot — the update applies automatically.

> SD card flashing only updates the application. Use Method 1 to update the bootloader or partition table.

#### Troubleshooting

**Device not detected:** Try a different cable/port. Install the [CH343P driver](https://www.wch-ic.com/downloads/CH343SER_ZIP.html).

**Flash failed:** Enter boot mode manually (see above). Try a lower baud rate (115200). Ensure no other app is using the COM port.

**Won't boot after flash:** Re-flash all three files using Method 1.

---

## Device Configuration

1. Click **Configure Screen** in the menu bar (visible when a screen is connected).
2. Edit settings and click **Save** — changes are written to non-volatile storage.

Key settings:

| Setting | Description |
|---------|-------------|
| CAN Baud Rate | CAN bus speed |
| OBD P2 Timeout (`can_p2`) | Max wait for initial OBD/UDS response (default 50 ms) |
| OBD P2* Timeout (`can_p2star`) | Max wait after a 0x78 pending response (default 5000 ms) |
| Request Gap (`can_gap`) | Minimum gap between successive OBD/UDS requests |

> If signals are unreliable, try increasing the P2 and P2* timeouts to match your ECU.

A **Reboot** button in the status bar sends a reboot command to the connected device.

For a CAN Extender, click **Configure CAN Extender** instead (settings: CAN ID, Baud Rate).

---

## On-Screen Menu

Long-press any empty area of the dashboard (~1 second) to open the on-screen menu.

| Option | Description |
|--------|-------------|
| **Back** | Return to the dashboard |
| **CAN Diagnostics** | Inspect raw CAN frames and signal activity |
| **Configuration** | Adjust brightness, CAN baud rate, and other settings on-device |

The device menu screen also displays the current **firmware version** so you can quickly confirm the version installed on the device.

A short tap on an empty area navigates to the next page.

---

## Signal Simulation

Test your dashboard without a real car. Studio sweeps all bound signals through a triangle wave animation, visible in the Preview Canvas and on a connected screen.

Click **Sim Off** in the status bar to open the simulation dialog. Each bound signal is listed with its min/max range and an active checkbox.

| Control | Description |
|---------|-------------|
| **Sweep Speed (ms)** | Time for one full min→max→min sweep |
| **Message Rate (Hz)** | CAN messages per second (1–100) |
| **Active** | Include or exclude individual signals |
| **Min / Max** | Override the sweep range per signal |

Click **Play** to start. The status bar button turns green (**Sim On**). Closing the dialog does not stop the simulation — reopen it to stop or adjust.

OBD2 device instances are fully supported in simulation.

---

## Live Simulation (Assetto Corsa)

Inject live telemetry from Assetto Corsa into a connected screen for real-world testing:

1. Start a session in Assetto Corsa.
2. Connect your screen in Studio — the status indicator transitions from *Disabled* → *Scanning* → *Live* automatically.
3. Telemetry (RPM, throttle, brake, gear, lap times, etc.) is injected via the `pc_simulators` protocol.

Add a Device Instance using the `pc_simulators` definition to bind simulator signals to widgets.

---

## CAN Logs

> ⚠️ **This feature is available in pre-release only (0.30.0.66+).**

The **CAN Log** button in the status bar opens the CAN logging dialog. It is enabled only when a device is connected.

### Starting and Stopping Logging

Click **Start** to begin capturing raw CAN frames from the connected device. Click **Stop** to end the session. The captured frames are kept in memory for the current session.

### Views

The CAN Log dialog has two tabs:

| Tab | Description |
|-----|-------------|
| **Table** | Shows each unique CAN message ID as a row. Columns display the message ID, data bytes, and timestamp. The table updates live as new frames arrive. |
| **Graph** | Plot signal values over time. Select one or more signals using the checkboxes to add them to the chart. The Y-axis auto-scales to fit the selected signal range. |

### Recording to File

Click **Record** to save incoming CAN frames to a log file on disk. A standard file-save dialog lets you choose the location and file name. Recording starts immediately and appends to the file until you click **Stop Recording**.

### Opening a Saved Log File

Click **Open File** to load a previously recorded CAN log. The file is displayed in the **Table** view for review without a live device connection.

---

## Licensing

Transferring dashboards to a device requires an active license.

1. Click **Help → License**, enter your key, and click **Activate**.
2. Once active, the **Transfer to Screen** button becomes available.

The license is stored locally and does not need to be re-entered on each launch.

---

## Experimental Features

Experimental features are functional but may change or be removed in future releases.

**Currently experimental:**
- Waveshare ESP32-P4 7" (`A-DASH-P4-7B`) — Transfer, OTA ⚠️ Pre-release (0.30.0.68)
- Waveshare ESP32-P4 10.1" (`A-DASH-P4`) — Transfer, OTA
- Round Gauge widget

**To enable:** Click **Help → Updates**, check **Enable experimental features**, click **Save**, and restart Studio. The **Updates** button shows an amber indicator while active.
