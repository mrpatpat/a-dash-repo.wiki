# User Manual

Welcome to A-Dash Studio! This manual covers everything you need to know to design, configure, and deploy custom dashboards to your A-Dash display device.

## Table of Contents

1. [Overview](#overview)
2. [Supported Hardware](#supported-hardware)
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
17. [On-Screen Configuration Menu](#on-screen-configuration-menu)
18. [Signal Simulation](#signal-simulation)
19. [Live Simulation (Assetto Corsa)](#live-simulation-assetto-corsa)
20. [Licensing](#licensing)
21. [Experimental Features](#experimental-features)

---

## Overview

**A-Dash Studio** is a Windows desktop application for creating and deploying fully custom dashboards to A-Dash display devices. It provides a WYSIWYG (What You See Is What You Get) editor where you can design multi-page dashboards, bind live CAN bus signals to widgets, define value transformations, and deploy the finished dashboard directly to your screen over USB.

Key capabilities:

- Drag-and-drop dashboard designer with a live preview
- Support for hundreds of pre-defined CAN signals from popular ECUs and protocols
- Pre-defined sensor library (NTC thermistors, linear pressure sensors, and more)
- Custom CAN protocol definitions via JSON or DBC file import
- Custom sensor definitions
- Various widgets for displaying values, gauges, buttons, and reference scales
- Value transformations: linear, lookup table, and discrete mapping
- Dynamic section coloring with optional flicker effects
- One-click deployment to connected A-Dash screens (5", 7", and 10.1" ESP32-P4)
- Firmware flashing and OTA (Over-the-Air) update support
- Live telemetry injection from Assetto Corsa for testing dashboards on your desktop

---

## Supported Hardware

A-Dash Studio supports the following display devices:

| Device | Display | Chipset | Status |
|--------|---------|---------|--------|
| **Waveshare ESP32-S3 5"** (`A-DASH-5B`) | 5-inch, 800×480 | ESP32-S3 | ✅ Released |
| **Waveshare ESP32-S3 7"** (`A-DASH-7C`) | 7-inch, 1024×600 | ESP32-S3 | ⚠️ Experimental |
| **Waveshare ESP32-P4 10.1"** (`A-DASH-P4`) | 10.1-inch MIPI DSI, 1280×800 | ESP32-P4 | ⚠️ Experimental |

> **Note:** Devices marked as *Experimental* require enabling experimental features in A-Dash Studio before their controls become visible. See [Experimental Features](#experimental-features).

### Waveshare ESP32-P4 10.1"

The Waveshare ESP32-P4 is a high-performance display board based on the ESP32-P4 chipset. It is identified as **Screen (P4)** in A-Dash Studio.

Hardware features:

- 10.1-inch MIPI DSI display (1280×800 resolution)
- GT911 capacitive touchscreen
- SD card support (via parallel SPI)
- CAN bus interface

All standard A-Dash Studio workflows (dashboard transfer, firmware flash, OTA update, device configuration) are supported for the ESP32-P4 device when connected over USB.

---

## Installation

Download the latest installer from the [Releases page](https://github.com/mrpatpat/a-dash-repo/releases) and run the setup wizard. A-Dash Studio is a Windows-only application.

After installation, all necessary firmware binaries are placed in:

```
C:\Program Files\A-Dash Studio\firmware\
```

---

## Connecting Your Device

1. Connect your A-Dash display to your PC using a USB cable (data-capable, not charge-only).
2. Launch A-Dash Studio.
3. In the **status bar** at the bottom of the window, use the **COM port dropdown** to select the device's serial port, then click **Connect**.
4. The device indicator changes to show the detected device type (e.g., *Screen (5")*, *Screen (7")*, or *Screen (P4)*).

> **Tip:** If the device is not detected, see the [Device Connection Troubleshooting](Device-Connection-Troubleshooting) guide.

Once connected you can:

- Transfer a dashboard to the screen *(requires an active license)*
- Stream live device logs (click **Logs** in the status bar)
- Update or flash firmware
- Read and write device configuration

### Auto-Reconnection

If the device disconnects unexpectedly (e.g. due to a cable being unplugged or a firmware reboot), A-Dash Studio automatically attempts to reconnect to the last known COM port. The studio will retry up to 15 times at 2-second intervals (~30 seconds total). The status bar reflects the reconnection progress. If reconnection fails, an alert is shown and you can reconnect manually.

---

## The Editor Interface

The studio window is divided into four main areas:

```
┌─────────────────────────────────────────────────────────────┐
│                        Menu Bar                             │
├──────────────┬──────────────────────────────┬───────────────┤
│  Page        │                              │               │
│  Manager     │        Preview Canvas        │   Inspector   │
│  (left top)  │        (center top)          │   Panel       │
│              │                              │   (right)     │
│  Color       ├──────────────────────────────┤               │
│  Manager     │      Widget Toolbox          │               │
│  (left btm)  │      (center bottom)         │               │
├─────────────────────────────────────────────────────────────┤
│                       Status Bar                            │
└─────────────────────────────────────────────────────────────┘
```

### Menu Bar

The top toolbar provides the following actions:

| Section | Button | Action |
|---------|--------|--------|
| File | New | Create a new blank project |
| File | Open | Open an existing `.dui` project file |
| File | Save | Save the current project |
| File | Save As | Save to a new file name |
| Edit | Device Instances | Manage CAN device bindings |
| Edit | Transformations | Manage value transformation rules |
| Edit | Custom CAN | Load a custom CAN protocol definition |
| Help | About | Version information |
| Help | Updates | Check for updates and toggle experimental features (enables 7" display, P4 display, and Round Gauge support) |
| Help | License | Enter or view license key |
| Help | Support | Open support resources (manual, bug reports, feature requests) |

### Preview Canvas (Center Top)

The canvas shows a real-time preview of the current page at the actual device resolution. Click any widget to select it. Drag selected widgets to reposition them. If a screen is connected, the preview is also mirrored live to the device.

### Widget Toolbox (Center Bottom)

The toolbox sits below the Preview Canvas and lists the available widget types. Drag any widget from the toolbox onto the **Preview Canvas** to add it to the current page.

### Page Manager (Left Panel, Top)

The Page Manager lists all pages in the project. Click a page to switch to it. Use the **+** button to add a page and the trash icon to delete one.

### Color Manager (Left Panel, Bottom)

Below the Page Manager, the Color Manager displays all named colors defined in the project. Use it to add, edit, or remove colors that widgets can reference.

### Inspector Panel (Right Panel)

When a widget is selected, the Inspector shows all its configurable properties (position, size, color, bound signal, transformation, etc.). Changes take effect immediately in the preview and, if a screen is connected, are mirrored to the device in real time.

### Status Bar (Bottom)

The status bar shows:

- COM port selector and **Connect/Disconnect** button
- Connected device type indicator
- **Logs** button (opens live device log stream)
- **Configure** button (opens device configuration when a screen is connected)
- **Transfer to Screen** button (appears when a compatible device is connected and a valid license is active)

---

## Creating a Project

1. Click **New** in the menu bar.
2. A blank project is created with one empty page and a default color palette.
3. Use **Save** or **Save As** to save your project as a `.dui` file.

Projects are JSON-based files with the `.dui` (Dashboard UI) extension.

---

## Working with Pages

A project can have multiple pages. Each page represents a full-screen layout that the user can navigate between on the device.

**Adding a page:** Click the **+** button in the Page Manager.

**Switching pages:** Click the page name in the Page Manager.

**Setting background color:** Select the page in the Page Manager and choose a background color using the color picker that appears.

**Deleting a page:** Select the page and click the trash icon. You cannot delete the last remaining page.

### Duplicating a Page

To copy an existing page along with all its widgets:

1. In the **Page Manager**, locate the page you want to duplicate.
2. Click the **copy icon** (📋) button next to the page name.
3. A new page is created immediately after the original, containing a full deep-copy of all widgets with freshly assigned IDs.

### Reordering Pages

The order of pages in the Page Manager determines the navigation order on the device (the firmware cycles through pages in list order).

To reorder pages:

1. In the **Page Manager**, locate the page you want to move.
2. Use the **▲** (up) and **▼** (down) arrow buttons next to the page name to move it one position at a time.
3. The ▲ button is hidden on the first page and the ▼ button is hidden on the last page.

---

## Adding and Configuring Widgets

### Available Widget Types

| Widget | Description | Binds Signal |
|--------|-------------|--------------|
| **Static Label** | Displays a fixed text string | No |
| **Signal Label** | Displays a live CAN signal value with optional unit | Yes |
| **Bar Gauge** | Visual horizontal/vertical bar representing a value | Yes |
| **Round Gauge** | Circular arc gauge representing a value *(requires experimental features)* | Yes |
| **Indicator** | Scalable icon with optional signal-driven color sections | Yes |
| **LED Strip** | A row of LEDs that light up proportionally to a signal value | Yes |
| **Action Button** | A tappable button that sends a CAN command or navigates to a page | No |
| **Static Scale** | A ruler/reference scale with tick marks | No |

### Adding a Widget

1. In the **Widget Toolbox**, locate the widget type you want.
2. Drag it onto the **Preview Canvas**. The widget is placed at the drop position.
3. Select the widget on the canvas to open its properties in the **Inspector**.

### Common Properties (All Widgets)

| Property | Description |
|----------|-------------|
| **X / Y** | Absolute pixel position on the page |
| **Width / Height** | Widget dimensions in pixels |
| **Z-Order** | Render depth (higher = in front) |

### Static Label Properties

| Property | Description |
|----------|-------------|
| **Text** | The text to display |
| **Font Size** | Text size in points |
| **Color** | Color asset ID for the text |
| **Horizontal Align** | Left, Center, or Right |
| **Vertical Align** | Top, Center, or Bottom |

> ⚠️ **Pre-release:** Dashboard text is now rendered using the **JetBrains Mono** monospaced font (replacing the previous Montserrat font). The monospaced font keeps number characters the same width, which eliminates the horizontal jitter that occurs when a rapidly-changing value is displayed. This change applies to all text-based widgets (Static Label, Signal Label) in the preview and on the physical display.

### Signal Label Properties

Inherits all Static Label properties, plus:

| Property | Description |
|----------|-------------|
| **Signal** | The CAN signal to display (device instance + signal ID) |
| **Transformation** | Value transformation to apply before display |
| **Show Unit** | Whether to show the unit suffix |
| **Decimal Places** | Number of decimal places |
| **Sections** | Value-range color rules (see [Color Sections](#color-sections)) |

### Bar Gauge Properties

| Property | Description |
|----------|-------------|
| **Signal** | The CAN signal to visualize |
| **Transformation** | Value transformation to apply |
| **Min Value** | Value at the empty end of the bar (range: −100,000 to +100,000) |
| **Max Value** | Value at the full end of the bar (range: −100,000 to +100,000) |
| **Bar Color** | Color asset ID for the filled portion |
| **Background Color** | Color asset ID for the unfilled portion |
| **Sections** | Value-range color rules |

### Action Button Properties

| Property | Description |
|----------|-------------|
| **Text** | Button label text |
| **Font Size** | Text size in points |
| **Action Type** | *CAN Command* – sends a CAN frame; *Page Navigate* – switches to another page |
| **Target Signal / Page** | Signal to trigger, or page to navigate to |

### Static Scale Properties

| Property | Description |
|----------|-------------|
| **Tick Count** | Number of tick marks |
| **Custom Labels** | Optional text labels at tick positions |
| **Tick Color** | Color asset ID |

### Round Gauge Properties

A Round Gauge displays a value as a circular arc, sweeping 270°. It is similar to a Bar Gauge but rendered as a circular indicator.

| Property | Description |
|----------|-------------|
| **Signal** | The CAN signal to visualize |
| **Transformation** | Value transformation to apply |
| **Min Value** | Value at the start of the arc |
| **Max Value** | Value at the end of the arc |
| **Arc Color** | Color asset ID for the filled arc (indicator) |
| **Background Color** | Color asset ID for the unfilled arc |
| **Show Labels** | Whether to display min/max value labels at the arc endpoints |
| **Sections** | Value-range color rules (same as Bar Gauge) |

### LED Strip Properties

An LED Strip displays a signal value as a row of circular LEDs that light up proportionally from left to right. The number of lit LEDs scales linearly between the configured minimum and maximum values.

| Property | Description |
|----------|-------------|
| **Signal** | The CAN signal to visualize |
| **Transformation** | Value transformation to apply |
| **Min Value** | Signal value at which no LEDs are lit |
| **Max Value** | Signal value at which all LEDs are lit |
| **LED Count** | Total number of LEDs in the strip (1–60) |
| **Default Color** | Color asset ID used when no section rule matches |
| **Sections** | Value-range color rules (same as Bar Gauge, max 8 sections) |

Unlit LEDs are always shown in a dark gray color. Lit LEDs use the color determined by the matching section rule, or the **Default Color** if no section matches.

**Example use cases:**

| Use Case | Min | Max | Example Sections |
|----------|-----|-----|-----------------|
| Fuel level (%) | 0 | 100 | 0–20 → Red (flicker), 20–100 → Green |
| Engine load (%) | 0 | 100 | 0–70 → Green, 70–90 → Yellow, 90–100 → Red |
| Boost pressure (bar) | 0 | 3 | 0–1 → Blue, 1–2 → Green, 2–3 → Red |

### Indicator Properties

An Indicator displays a scalable icon (e.g., a turn-signal arrow, warning light, battery indicator) that can change color based on a signal value. The icon is rendered from a built-in automotive icon font and always remains visible; when flicker is active, the icon alternates between the section color and the default color.

| Property | Description |
|----------|-------------|
| **Icon** | The icon to display (selected from the built-in icon library, or *None* for a plain colored square) |
| **Font Size** | Icon size in pixels (10–148) |
| **Default Color** | Color asset ID used when no section rule matches |
| **Background Color** | Color asset ID for the widget background |
| **Signal** | The CAN signal that drives section color changes |
| **Transformation** | Value transformation to apply before section evaluation |
| **Sections** | Value-range color rules (same as Bar Gauge) |

**Available icons** include: chevron/caret arrows (left, right, up, down), warning triangle, alert circle, check, close, ban, car, cog, wrench, bolt, gas pump, thermometer, battery (full/¾/½/¼/empty), power, bell, eye, circle, tachometer, Bluetooth, Wi-Fi, SD card, checkered flag, clock, snowflake, sun, lightbulb, oil can.

**Example — blinking turn signal:**
- Icon: *Caret Right*
- Section: value 1–100, color *Orange*, flicker enabled at 500 ms interval
- When the turn signal CAN value is 1–100, the arrow flickers orange; otherwise it shows the default color.

#### Indicator Click Actions

> ⚠️ This feature is available in pre-release only.

Indicators can optionally trigger an action when tapped on the screen. An **ACTION** section in the Inspector provides the following controls:

| Property | Description |
|----------|-------------|
| **Action Type** | *None* – tapping navigates to the next page (default behavior); *CAN Action* – sends a CAN command; *Screen Action* – performs a built-in navigation action |
| **Device** | *(CAN Action only)* The device instance from which to choose an action |
| **Action** | *(CAN Action / Screen Action)* The specific action to trigger |
| **Target Page** | *(Screen Action → Go to Page only)* The page to navigate to when tapped |

When **Action Type** is set to *None*, the indicator retains its default behavior of cycling to the next dashboard page when tapped. Once any other action type is configured, that custom action is executed instead and the default page navigation is suppressed.

### Widget Keyboard Shortcuts

When a widget is selected on the **Preview Canvas**, the following keyboard shortcuts are available:

| Shortcut | Action |
|----------|--------|
| **Ctrl+C** | Copy the selected widget to the clipboard |
| **Ctrl+V** | Paste the copied widget onto the current page (offset by 10 px) |
| **Delete** | Delete the selected widget |

> **Note:** Keyboard shortcuts are disabled when a text input field (e.g. the widget label or numeric field in the Inspector) has keyboard focus, so typing in the Inspector works normally.

### Color Sections

Sections let you change a widget's color dynamically based on the current signal value. For example, a bar gauge can be green below 3000 RPM, yellow between 3000–5000, and red (with flicker) above 5000.

To add a section:

1. Select a Signal Label or Bar Gauge widget.
2. In the Inspector, scroll to **Sections** and click **Add Section**.
3. Set the **Min Value**, **Max Value**, and **Color** for that range.
4. Optionally enable **Flicker** for an alert effect.
5. If Flicker is enabled, use the **Flicker Interval** slider to set the flash rate (50–1000 ms).

Sections are evaluated after the numeric transformation and before display formatting.

---

## Device Instances and CAN Signals

A **Device Instance** links a named CAN device to your project. For example, you might add an instance called *"Engine"* that refers to the `generic_obd2` protocol, and another called *"Transmission"* for a custom gearbox ECU.

### Adding a Device Instance

1. Click **Edit → Device Instances** in the menu bar.
2. Click **Add** in the Device Instances dialog.
3. Choose a **Device Definition** from the list of supported protocols.
4. Enter an **Instance Name** (e.g., "Engine").
5. Optionally set a **Base CAN ID** offset if your device uses a non-standard base address.
6. Click **Save**.

### Supported CAN Protocols

| Protocol | Description |
|----------|-------------|
| `generic_obd2` | OBD-II over CAN (UDS/OBD) |
| `ecumaster_emublack` | ECUmaster EMU Black engine ECU |
| `maxxecu` | MaxxECU engine management |
| `megasquirt` | MegaSquirt fuel injection |
| `pc_simulators` | Assetto Corsa / rFactor telemetry |
| `bmw_e46` | BMW E46 3-series CAN |
| `bmw_e8x_e9x_k-can1` | BMW E90/E91/E92/E93 K-CAN1 |
| `hardwireelectronics_pdm` | Hardwire Electronics PDM |
| `adash_can_io_extender` | A-Dash CAN I/O Extender |

### Loading or Creating a Custom CAN Protocol

If your ECU or device is not in the list, you can define a custom CAN protocol using the **Custom CAN** dialog:

1. Click **Edit → Custom CAN** in the menu bar.
2. The **Custom CAN Definition** dialog opens, showing any already-loaded custom protocol.
3. You can:
   - **Manually enter signals** by filling in the signal properties directly in the dialog.
   - **Import from a DBC file** by clicking **Import DBC** and selecting a `.dbc` file. Studio parses the DBC and populates the signal list automatically.
4. Assign a **Device Name** for the protocol.
5. Add, edit, or remove signals as needed.
6. Click **Save**. The definition is saved to `%APPDATA%\A-Dash Studio\userdata\definitions\` and becomes available in signal pickers alongside built-in protocols.

**DBC import supports:** message IDs, signal names, start bit, bit length, byte order (Intel/Motorola), signedness, scale factor, offset, and unit.

> **Tip:** User-defined CAN definitions survive Studio updates — they are stored in AppData, not inside the installation directory.

Refer to the existing files in `can-protocols/definitions/` for the expected JSON format if you prefer to author definitions by hand.

### Binding a Signal to a Widget

1. Select a Signal Label or Bar Gauge widget on the canvas.
2. In the Inspector, click the **Signal** picker.
3. Choose a **Device Instance** from the left list.
4. Choose a **Signal** from the right list (filtered by the selected instance).
5. Click **Select**.

The widget will now display that signal's live value when the dashboard is deployed to the screen or when live simulation is active.

---

## Custom Sensor Definitions

A-Dash Studio includes a library of pre-defined sensors (NTC thermistors, linear pressure sensors, and more). If your sensor is not in the library, you can define it yourself using the **Custom Sensor Definition** dialog.

### Adding a Custom Sensor

1. Open the **Transformations** dialog (**Edit → Transformations**).
2. When creating or editing a transformation that uses a **Lookup Table**, click the **Sensor Library** button.
3. Click **New Sensor** to open the Custom Sensor Definition dialog.
4. Enter a **Name**, **Manufacturer**, and optional **Part Number**.
5. Select the **Sensor Type** (NTC or PTC) and **Value Unit** (°C, °F, bar, psi, etc.).
6. Choose the **Method** for defining the sensor's characteristic curve:

| Method | Description |
|--------|-------------|
| **Table** | Manually enter resistance-vs-value data points |
| **Beta Equation** | Generate the curve from NTC beta parameters: R₀, T₀ (°C), and β coefficient |
| **Steinhart-Hart** | Generate the curve from three Steinhart-Hart coefficients A, B, C |

7. Fill in the required parameters for the chosen method. Studio previews the resulting lookup table.
8. Set the recommended **Pull Resistor** value (Ω) and **Circuit Type** (pull-up or pull-down).
9. Click **Save**. The sensor is saved to `%APPDATA%\A-Dash Studio\userdata\sensors\` and immediately available in the sensor library.

> **Tip:** User-defined sensors survive Studio updates — they are stored in AppData, not inside the installation directory.

---

## Transformations

Transformations define how a raw CAN signal value is converted into a human-readable display value. Each transformation has two stages:

1. **Numeric Processing** – Converts the raw integer from the CAN frame into an engineering value.
2. **Display Formatting** – Converts the engineering value into a display string.

### Creating a Transformation

1. Click **Edit → Transformations** in the menu bar.
2. Click **Add** in the Transformations dialog.
3. Give the transformation a name (e.g., "Engine Temp").
4. Configure the numeric and display stages as described below.
5. Click **Save**.

### Numeric Processing Types

| Type | Description |
|------|-------------|
| **Pass-through** | No conversion; raw value is used as-is |
| **Linear** | `output = raw × factor + offset` |
| **Lookup Table** | Interpolated table of (input, output) pairs. Useful for non-linear sensors (NTC thermistors, non-linear pressure sensors) |

### Display Formatting Types

| Type | Description | Example Output |
|------|-------------|----------------|
| **Simple Unit** | Append a unit string | `3500 RPM` |
| **Discrete** | Map integer values to text labels | `0 → "Neutral"`, `1 → "Drive"` |
| **DateTime** | Format a UNIX timestamp | `14:32:45` |

### Assigning a Transformation to a Widget

In the widget **Inspector**, click the **Transformation** picker and select the desired transformation. The preview canvas will immediately reflect the formatted output.

---

## Color Management

Colors are stored as named assets and referenced by widgets using a numeric ID (0–255). This allows you to change a color in one place and have it update across all widgets that use it.

### Adding a Color

1. In the **Color Manager** panel (bottom-right), click **Add Color**.
2. Enter a name (e.g., "Primary", "Warning Red").
3. Pick a color using the color picker or enter a hex value.
4. Click **Save**. The color is assigned an ID automatically.

### Editing a Color

Click any color swatch in the Color Manager to open the editor. Change the name or color value and save.

### Deleting a Color

Select a color and click the trash icon. Colors that are in use by widgets cannot be deleted until those references are removed.

---

## Boot Screen Image

A-Dash Studio lets you set a custom image that is displayed on the device screen while the dashboard is loading (the "boot screen" or "splash screen"). By default, an A-Dash logo is shown.

### Setting a Custom Boot Screen

1. Click the **Boot Image** button in the **menu bar**.
2. A file picker opens — select a PNG, JPG, or BMP image.
3. Studio scales the image to fit within 1024×600 pixels (aspect-ratio preserved, never upscaled) and converts it to the device's RGB565 format.
4. The image is stored inside the `.dui` project file.
5. When you **Transfer to Screen**, the boot image is sent to the device together with the dashboard layout.

> **Tip:** For the sharpest result, provide a source image at 1024×600 pixels. Images smaller than this are not upscaled.

---

## Transferring to Your Screen

Once your dashboard is ready and a compatible screen is connected:

1. Ensure the device shows as connected in the **status bar**.
2. Click **Transfer to Screen** in the status bar (visible only with an active license and a screen device connected).
3. A progress dialog shows transfer speed and estimated time.
4. After a successful transfer, the device automatically reboots and displays your new dashboard.

> **Note:** Transferring requires an active A-Dash Studio license. See [Licensing](#licensing).

---

## Updating Firmware

A-Dash Studio can update the firmware of connected devices in two ways.

### OTA Update (Recommended)

OTA (Over-the-Air) updates transfer the firmware binary directly over the USB serial connection:

1. Click **OTA Update** in the device section of the menu bar.
2. Browse to the firmware `.bin` file you want to install.
3. The transfer progress is shown in a dialog.
4. After the transfer completes, the device reboots and applies the update automatically.
5. The previous firmware is kept as a fallback partition.

### Flash Firmware (Full Re-flash)

For a complete firmware re-flash (e.g., after a corrupted firmware or partition layout change):

1. Click **Flash FW** in the device section of the menu bar.
2. Select your device model:
   - **Screen (5")** – Waveshare ESP32-S3 5-inch display
   - **Screen (7")** – Waveshare ESP32-S3 7-inch display *(requires experimental features enabled)*
   - **Screen (P4)** – Waveshare ESP32-P4 10.1-inch display *(requires experimental features enabled)*
3. Studio downloads the latest firmware from GitHub if needed.
4. The flashing sequence runs automatically and the device reboots when done.

> **Note:** The **Screen (7")** and **Screen (P4)** options are only visible when experimental features are enabled. See [Experimental Features](#experimental-features).

For manual flashing using external tools, see [Manual Firmware Flashing](Manual-Firmware-Flashing).

---

## Device Configuration

After connecting a screen, you can read and write its configuration directly from Studio:

1. Click **Configure Screen** in the device section of the menu bar (visible when a screen is connected).
2. The dialog loads all configuration keys from the device.
3. Edit any setting (brightness, CAN baud rate, orientation, OBD timing, etc.).
4. Click **Save**. Studio writes each changed value back to the device, which persists the settings in non-volatile storage.

Notable configurable settings for display devices include:

| Setting | Description |
|---------|-------------|
| CAN Baud Rate | CAN bus speed (e.g., 500k bps) |
| OBD P2 Timeout (`can_p2`) | Maximum wait time (ms) for an initial OBD/UDS response. Valid values: 10, 25, 50 (default), 75, 100, 150, 200, 250, 500 ms |
| OBD P2* Timeout (`can_p2star`) | Maximum wait time (ms) after a 0x78 pending response. Valid values: 1000, 2000, 3000, 5000 (default), 7000, 10000 ms |
| Request Gap (`can_gap`) | Minimum gap (ms) between successive OBD/UDS requests |

> **Tip:** If your ECU responds slowly to OBD-II/UDS requests and signals appear unreliable, try increasing the P2 and P2* timeouts to match your ECU's response characteristics.

### Rebooting the Device

A **Reboot** button is available in the device section of the status bar when a screen is connected. Clicking it sends a reboot command to the device over the serial connection. This is useful after applying configuration changes or for troubleshooting.

For a CAN Extender device, click **Configure CAN Extender** instead. The configurable settings are:

| Setting | Description |
|---------|-------------|
| CAN ID | Base CAN ID used for messages |
| Baud Rate | CAN bus speed (250k / 500k / 1M bps) |

---

## On-Screen Configuration Menu

The A-Dash display firmware includes a built-in on-screen menu that you can access directly on the device — no PC connection required.

### Opening the Menu

**Long-press** any empty area of the dashboard screen (hold for ~1 second). The on-screen menu overlays the current dashboard page.

### Menu Options

| Option | Description |
|--------|-------------|
| **Back** | Dismiss the menu and return to the dashboard |
| **CAN Diagnostics** | Open the CAN diagnostics overlay to inspect raw CAN frames and signal activity |
| **Configuration** | Open the on-device configuration screen to adjust settings such as brightness and CAN baud rate directly on the device |

### Page Navigation

A short tap on any empty area of the dashboard navigates to the next page. This allows you to cycle through pages without opening the on-screen menu.

---

## Signal Simulation

Signal Simulation lets you test your dashboard layout directly in A-Dash Studio, without a real car or a physical CAN bus. It drives all signals bound in the current project through a sweeping animation so you can check colors, sections, gauges, and indicators live in the **Preview Canvas** — and optionally on a connected screen.

### Opening the Signal Simulation Dialog

1. In the **status bar**, click the **Sim Off** button.
2. The **Signal Simulation** dialog opens, listing every signal that is bound to a widget in the current project.
3. Each row shows:
   - **Signal name** and device instance
   - **Min / Max** fields (pre-filled from the widget's configured range)
   - An **Active** checkbox to include or exclude that signal from the sweep

### Configuring the Simulation

| Control | Description |
|---------|-------------|
| **Sweep Speed (ms)** | Time in milliseconds to complete one full sweep from min to max and back (triangle wave) |
| **Message Rate (Hz)** | How many CAN messages are sent per second (1–100 Hz) |
| **Active checkbox** | Enable/disable individual signals in the sweep |
| **Min / Max fields** | Override the sweep range for a specific signal |

### Starting and Stopping

- Click **Play** to start the simulation. The **Sim Off** button in the status bar changes to **Sim On** (green indicator).
- Click **Stop** (or the **Play** button again) to freeze the simulation.
- Closing the dialog **does not stop** the simulation — it continues running in the background. Reopen the dialog to view or change its state.

### Testing on a Connected Screen

If a device is connected, simulated CAN frames are transmitted to the screen via the serial connection, so you can verify the full dashboard experience on the actual hardware.

### OBD2 Device Simulation

> ⚠️ This fix is available in pre-release only.

Signal Simulation now correctly supports **OBD2 devices** (e.g. `generic_obd2`). Previously, signals from OBD2 device instances were not transmitted during simulation. Signals from any OBD2 device instance bound in your project now participate in the sweep animation and are sent to a connected screen just like standard CAN signals.

---

## Live Simulation (Assetto Corsa)

If you have Assetto Corsa installed, you can inject live telemetry data into a connected A-Dash screen for testing your dashboard without a real car:

1. Open Assetto Corsa and start a session.
2. In A-Dash Studio, connect to your screen as usual.
3. The simulation service will automatically detect the running game (the status indicator transitions from *Disabled* → *Scanning* → *Live*).
4. When *Live*, telemetry data (RPM, throttle, brake, gear, lap times, and more) is injected into the connected screen via the `pc_simulators` protocol.

To use simulator signals in your dashboard, add a Device Instance using the `pc_simulators` device definition and bind its signals to your widgets.

---

## Licensing

Some features — including transferring dashboards to devices — require an active A-Dash Studio license.

1. Click **Help → License** in the menu bar.
2. Enter your license key in the text field.
3. Click **Activate**. Studio validates the key online.
4. Once active, the **Transfer to Screen** button becomes available.

The license state is persisted locally. You do not need to re-enter the key each time you launch Studio.

---

## Experimental Features

Some features in A-Dash Studio are marked as *experimental*. These features are functional but may change, break, or disappear in future releases. No warranty is provided and bug support is limited.

**Features currently behind the experimental flag:**

- **Waveshare ESP32-S3 7"** (`A-DASH-7C`) device support — Transfer to Screen, OTA Update, and Flash Firmware options
- **Waveshare ESP32-P4 10.1"** (`A-DASH-P4`) device support — Transfer to Screen, OTA Update, and Flash Firmware options
- **Round Gauge** widget in the Widget Toolbox

### Enabling Experimental Features

1. Click **Help → Updates** in the menu bar.
2. In the **Updates & Features** dialog, check **Enable experimental features**.
3. Click **Save**.
4. Restart A-Dash Studio for the change to take effect.

Once enabled, the experimental device options and widgets become visible in the UI. The **Updates** button in the menu bar shows an amber indicator while experimental features are active.

> **Warning:** Experimental features may change without notice. Use them at your own risk.

