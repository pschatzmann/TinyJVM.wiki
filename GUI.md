`tinyjvm.gui` is a small widget toolkit written in Java, after Google's
[Material Design 3](https://m3.material.io/) components. The widgets, their layout, their state and their events are
Java (`lib/java/tinyjvm/gui`); the C++ side is a thin device layer. The same sketch runs on the desktop (an SDL window)
and on an ESP32-S3 with a touch display; only the board declaration differs.

The widgets and layouts are those of [TinyMaterialDesign](https://github.com/pschatzmann/TinyMaterialDesign), the
C++ Material Design 3 library on TinyGPU, with the same names. Its themes (color schemes, dark mode), virtualized
lists and its `App`/`Screen`/`Page` structure are not ported (see [Potential improvements](Potential-improvements)).

Each element below has a picture. The pictures are made by the UiDemo sketch: `ElementShots` draws each page of the
`Elements` demo and saves it with `Canvas.screenshot()` (run the desktop program with `TJVM_MAIN=ElementShots`). The
same pages are the `Elements` entry of the demo's menu, on the desktop and on the ESP32-S3.

**Elements:** [Actions](#actions) | [Selection](#selection) | [Rows](#rows) | [Text](#text) | [Progress](#progress) | [Containment](#containment) | [Overlays](#overlays) | [Navigation](#navigation) | [Pages](#pages) | [Icons](#icons) | [Layouts](#layouts)
**How it works:** [Architecture](#architecture) | [The sketch](#the-sketch) | [Building](#building) | [The demos](#the-demos) | [WiFi](#wifi)

## Actions

### Button

A filled button with a text; the click handler runs when the touch ends on it.

![Button](images/gui/button.png)

### IconButton

A round button with an icon of Icons, standard, filled or tonal.

![IconButton](images/gui/icon-button.png)

### FloatingActionButton

The main action of a screen, floating over the content.

![FloatingActionButton](images/gui/floating-action-button.png)

### SegmentedButton

Connected segments of which one is selected.

![SegmentedButton](images/gui/segmented-button.png)

### Chip

A compact action or filter; a selectable chip toggles.

![Chip](images/gui/chip.png)

## Selection

### Checkbox

A box that is checked or not.

![Checkbox](images/gui/checkbox.png)

### RadioButton

One choice of a group (RadioGroup selects one at a time).

![RadioButton](images/gui/radio-button.png)

### Switch

An on/off switch.

![Switch](images/gui/switch.png)

### Slider

A value between a minimum and a maximum, set by dragging.

![Slider](images/gui/slider.png)

## Rows

### SliderRow

A caption and its value, with a slider below.

![SliderRow](images/gui/slider-row.png)

### SwitchRow

A caption with a switch at the right; a tap on the row toggles it.

![SwitchRow](images/gui/switch-row.png)

### RadioRow

A radio button with a caption; a tap on the row selects it. Add the rows to a `RadioGroup` (`group.add(row)`) so
that one at a time is selected.

![RadioRow](images/gui/radio-row.png)

### KeyValueRow

A key at the left, its value at the right: a line of a details page.

![KeyValueRow](images/gui/key-value-row.png)

## Text

### Label

One line of text in the body, title or headline font.

![Label](images/gui/label.png)

### TextBlock

Text over several lines, wrapped at the spaces; heightFor() gives its height.

![TextBlock](images/gui/text-block.png)

### TextField

A one-line text input, typed with the on-screen keyboard; optionally masked.

![TextField](images/gui/text-field.png)

### TextArea

A text input over several lines.

![TextArea](images/gui/text-area.png)

### SearchBar

A rounded text input for a search.

![SearchBar](images/gui/search-bar.png)

### TimeField

The entry of a time of day; only times that can be valid are accepted.

![TimeField](images/gui/time-field.png)

### TimeKeypad

The keypad of a TimeField; keys that cannot give a valid time are faded.

A time of day in 24 hours: `pad.setTarget(field)`; Done calls the field's `setOnSubmit` handler, and
`minutesOfDay()` gives the value.

![TimeKeypad](images/gui/time-keypad.png)

### Keyboard

The on-screen keyboard: letters, digits and symbols (?123 and #+=).

Three layouts: the letters with `shift` (one capital) and `?123`; the digits and common symbols with `#+=`; the other
symbols. `ABC` goes back to the letters. Together they have every printable ASCII character. The keyboard starts with
the letters each time it opens and each time another input gets the focus. Register it with
`TextInput.useKeyboard(keyboard)`: a tap on an input focuses it and shows the keyboard, a tap elsewhere hides it.

![Keyboard](images/gui/keyboard.png)

## Progress

### LinearProgressIndicator

Progress as a bar.

![LinearProgressIndicator](images/gui/linear-progress-indicator.png)

### CircularProgressIndicator

Progress as a ring.

![CircularProgressIndicator](images/gui/circular-progress-indicator.png)

### StatTile

One value with a caption and a unit, for dashboards.

![StatTile](images/gui/stat-tile.png)

### LineChart

Values over time, one line per series.

![LineChart](images/gui/line-chart.png)

## Containment

### Card

A rounded surface with a title and a text.

![Card](images/gui/card.png)

### MediaCard

A card for a picture, with a caption.

![MediaCard](images/gui/media-card.png)

### ListItem

A row of a list: a title and a supporting text.

![ListItem](images/gui/list-item.png)

### Divider

A thin line between groups.

![Divider](images/gui/divider.png)

### Badge

A small count or dot, e.g. on an icon.

![Badge](images/gui/badge.png)

### Banner

A message across the top of a screen, with actions.

![Banner](images/gui/banner.png)

### Carousel

A row of items that scrolls by a drag.

The carousel takes the touches on its items: a drag scrolls (and snaps to an item, reported to the listener), and a
touch that does not move is a tap on the item under it.

![Carousel](images/gui/carousel.png)

### ScrollContainer

Content taller than its area: it scrolls by a drag, with a scroll bar.

A drag that starts on a widget scrolls, and a touch that does not move is a tap on the widget. A widget that follows
drags itself (a slider, a carousel; `wantsDrag()`) keeps them.

![ScrollContainer](images/gui/scroll-container.png)

## Overlays

### Dialog

A modal dialog with a title, a message and buttons.

The buttons are children added with `add()`. The dialog takes every touch while it is shown; a tap outside the panel
(on the scrim) hides it and calls `setOnScrim`. Drawer and BottomSheet do the same.

![Dialog](images/gui/dialog.png)

### Menu

A pop-up list of items; an item can have an icon.

An item can have an icon at its right end (`Menu.Icon`, for example `WifiSignalIcon` and `RefreshIcon`), and
`addAction` adds an item that keeps the menu open. A tap outside closes the menu.

![Menu](images/gui/menu.png)

### Snackbar

A short message at the bottom, with an optional action.

![Snackbar](images/gui/snackbar.png)

### Tooltip

A short text next to an element for a moment.

![Tooltip](images/gui/tooltip.png)

### BottomSheet

A panel that slides up from the bottom, with items.

![BottomSheet](images/gui/bottom-sheet.png)

### Drawer

A panel from the left edge, e.g. for navigation.

![Drawer](images/gui/drawer.png)

## Navigation

### AppBar

The bar at the top of a screen, with its title.

![AppBar](images/gui/app-bar.png)

### StatusBar

The system bar: the time, Bluetooth, WiFi and the battery.

The time is a `StatusClock` (a `SimpleDateFormat` pattern; empty or a placeholder until the device's clock is set).
More items go in with `addLeft`/`addRight` (`StatusIconItem`, or a `StatusBarItem` of your own).

![StatusBar](images/gui/status-bar.png)

### TabBar

Tabs across the top; one is selected.

![TabBar](images/gui/tab-bar.png)

### NavigationBar

The bottom navigation: icons with labels, the selected one in a pill.

![NavigationBar](images/gui/navigation-bar.png)

### NavigationRail

Navigation down the side, for wide screens.

IconButton, NavigationBar and NavigationRail take the icon names of `Icons` (`addDestination(icon, label)`).

![NavigationRail](images/gui/navigation-rail.png)

## Pages

### WifiLoginPage

WiFi selection and login: the networks, the password, Connect.

See [WiFi](#wifi) below.

![WifiLoginPage](images/gui/wifi-login-page.png)

### FileDialog

Choosing a file: folders first, sizes, Up, Cancel and Open.

The entries of a directory through `java.io.File`. The list scrolls by dragging; a tap opens a folder or selects a
file; Up stops at `setRoot`. The result goes to a `FileDialog.Listener`. `FileDemo` starts on the card (`/sd`) on the
device and in the working directory on the desktop.

![FileDialog](images/gui/file-dialog.png)

### GestureArea

An invisible area that reports taps, long presses and swipes (left: next, right: previous).

![GestureArea](images/gui/gesture-area.png)

## Icons

### Icons

The icons of Icons.draw(), and the signal, WiFi and battery indicators.

`Icons.draw(name, x, y, w, h, color, thickness)` draws one of 14 icons (`check`, `close`, `plus`, `menu`, `search`,
`bell`, `lock`, `bluetooth`, ...), and `signalBars`, `wifiStrength` and `battery` show a value.

![Icons](images/gui/icons.png)

## Layouts

The layouts are calculators, not widgets: they compute `Bounds` (a rectangle), which a widget takes with
`setBounds(bounds)`. For example `new LinearLayout(area, LinearLayout.HORIZONTAL, 8).itemRect(1, 3)` is the second of
three equal items, and `new AnchorLayout(screen, 16).rect(AnchorLayout.BOTTOM_RIGHT, 56, 56)` the place of a floating
action button.

### LinearLayout

Items side by side or one above the other, equal or weighted.

![LinearLayout](images/gui/linear-layout.png)

### GridLayout

Cells of the same size, as many columns as fit.

![GridLayout](images/gui/grid-layout.png)

### FlowLayout

Items of different widths, wrapping to the next row.

![FlowLayout](images/gui/flow-layout.png)

### SplitLayout

Two panes: a fixed size or a share for the first, the rest for the second.

![SplitLayout](images/gui/split-layout.png)

### TableLayout

Columns and rows of their own sizes.

![TableLayout](images/gui/table-layout.png)

### AnchorLayout

A rectangle at a corner, an edge or the center.

![AnchorLayout](images/gui/anchor-layout.png)

### StackLayout

A rectangle centered on another, or a row of overlapping ones.

![StackLayout](images/gui/stack-layout.png)

### RadialLayout

Items evenly spaced on a circle (a dial).

![RadialLayout](images/gui/radial-layout.png)

## Architecture

| Part | Where | What it does |
|------|-------|--------------|
| Sketch | `examples/UiDemo/UiDemo.ino` | Declares the board, mounts the microSD card on the device, and runs the Java program. Contains no GUI logic. |
| Natives | `src/tinyjvm/gui/CanvasNatives.h` | Binds the natives of `tinyjvm/gui/Canvas` to the device and runs the Java main class (`runCanvasMain`). |
| Device interface | `src/tinyjvm/gui/CanvasDevice.h` | The abstract drawing, text, clip, present, event and touch calls. |
| Devices | `src/tinyjvm/gui/SdlCanvas.h`, `src/tinyjvm/gui/TinyGpuCanvas.h` | The implementations. They use TinyGPU and TinyFonts, and convert colours to the display's format. |
| Platform device | `src/tinyjvm/gui/PlatformCanvas.h` | `PlatformCanvas`: `TinyGpuCanvas` on the ESP32, `SdlCanvas` on the desktop, and `programEnded(rc)` (the desktop process exits). |
| WiFi | `src/tinyjvm/gui/WifiNatives.h` | `bindWifi`: the natives of `DeviceWifi` over the board's `WiFi` class. |

The device draws with the values Java gives it and reports the touch and the raw input events. It has no
widget logic.

The device draws with the values Java gives it and reports the touch and the raw input events. It has no widget
logic.

- **Canvas**: besides rectangles and text, `line`, `circle`, `fillCircle` and `arc`, and `screenshot(path, x, y, w, h)`,
  which writes a rectangle of the last frame as a BMP file through the VM's file system (on the device, to the card).

### The sketch

```cpp
#if defined(ESP32)
tinygpu::LCDBoardESP32S3_2_8Display board;   // the Hosyond 2.8" ESP32-S3 display, 240x320
#else
tinygpu::LCDBoardDesktopSDL board(240, 320);  // an SDL window of the same size
#endif
PlatformCanvas canvas(board);                 // the size of the board
TinyJVM::ArrayClassSource classes(kClassTable, kClassCount);

void setup() {
  Serial.begin(115200);
  TinyJVM::logging::setSink(TinyJVM::logging::serialSink);
  ...
  int rc = tinyjvm_gui::runCanvasMain(classes, canvas, "Launcher", tinyjvm_gui::bindWifi);
  tinyjvm_gui::programEnded(rc);
}
```

The classes are embedded (`JavaClasses.h`), as in the other sketches: every Java source of `examples/UiDemo` is an
entry point, so all the demos are in the firmware. `runCanvasMain` takes an optional function that binds more
natives before the program runs; `bindWifi` adds the WiFi natives, and a sketch without it does not link the WiFi
library. On the device the microSD card is mounted at `/sd` and `java.io` reads it through `PosixFileSystem`.

On the desktop the sketch runs on the [Arduino-Emulator](https://github.com/pschatzmann/Arduino-Emulator), which
supplies `main()`, `Serial` and the Arduino API, so the code is the same. `TJVM_MAIN` (an environment variable)
starts one demo directly instead of the launcher.

### Building

Desktop (an SDL window; needs SDL2, a JDK, TinyGPU and the Arduino-Emulator, which CMake fetches unless
`TJVM_TGPU_DIR` and `TJVM_EMULATOR_DIR` name local checkouts, and a local TinyFonts checkout):

```sh
cmake -S . -B build-ui -DTJVM_UI_DESKTOP=ON -DTJVM_TGPU_DIR=/path/TinyGPU -DTJVM_TINYFONTS_DIR=/path/TinyFonts \
      [-DTJVM_EMULATOR_DIR=/path/Arduino-Emulator]
cmake --build build-ui --target tjvm_ui
build-ui/examples/UiDemo/tjvm_ui                       # the launcher
TJVM_MAIN=Showcase4 build-ui/examples/UiDemo/tjvm_ui   # one demo
```

The build compiles the demos and the class library and embeds the classes they reach (`Tools embed-app`).

ESP32-S3 (needs PSRAM and a 3 MB application partition; the firmware is about 1.9 MB):

```sh
java tools/Tools.java sketches UiDemo \
  --compile esp32:esp32:esp32s3:PSRAM=opi,FlashSize=16M,PartitionScheme=huge_app --upload /dev/ttyACM0
```

### The demos

`Launcher` is the menu: a status bar at the top (the time, and the state and strength of the demos' WiFi), a button
per demo, and a home button (×) in the top right corner of each demo to come back. The home button is an overlay
(`Gui.setOverlay(widget)`): it stays over every screen of a demo, also when the demo changes its screens.
`Gui.run(root)` called while the frame loop runs (from a click handler) replaces the screen and returns, so a
demo's `main()` works both from the launcher and on its own. `Gui.show(root)` switches the screen directly, and
`Gui.render(root)` draws one frame without the loop (for screenshots and tests).

| Demo | What it shows |
|------|---------------|
| `Demo` | a label, a button and a switch |
| `Showcase` to `Showcase3` | the widgets on one screen, with tabs, a dialog, a menu and a tooltip |
| `Showcase4` | the text inputs and the on-screen keyboard |
| `WifiDemo` | the WiFi login page |
| `FileDemo` | the file dialog |
| `Elements` | every element on a page of its own (56 pages): swipe, or tap `<` and `>` |
| `ControlTests` | not in the menu: taps and drags every control and checks its state and listeners (`TJVM_MAIN=ControlTests`, 65 checks) |
| `ElementShots` | not in the menu: saves a picture of each page of `Elements` (`TJVM_MAIN=ElementShots`), the pictures on this page |

## WiFi

`WifiLoginPage` works with a `WifiControl`. `DeviceWifi.create()` returns the board's WiFi (`DeviceWifi`, the
natives of `bindWifi`) on the ESP32, and a `SimulatedWifi` elsewhere (the password of its secured networks is
`demo`). The page lists the networks in a pop-up, with the signal strength as bars and a padlock for secured
networks, connects and shows the state.

`WifiControl` delivers the scan results to a `WifiControl.Listener`: `networkFound` for a new network,
`networkChanged` when a network's signal changes by a bar, and `scanFinished`. The events are delivered by `poll()`,
on the program's thread (the page calls it in every frame), because the board's WiFi runs on a task of its own that
must not call into the VM. While the list is open the page scans continuously (`setContinuousScan`), so the list
grows as networks are discovered; its first row shows the scan and clears the list and scans again when tapped.
It shows the 6 strongest networks.

Gaps: the page does not scroll a field to the top when the keyboard opens, so the Connect button may be under the
keyboard (Enter on the keyboard connects); the status line has one colour, so a failed connection is not red; the
list button uses the menu icon, as there is no chevron icon.
