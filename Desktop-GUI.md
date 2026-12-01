`tinyjvm.gui` is a small widget toolkit written in Java. The widgets, their layout, their state and their
events are Java (`lib/java/tinyjvm/gui`). The C++ side is a thin device layer. The same sketch runs on the
desktop (an SDL window) and on an ESP32-S3 with a touch display; only the board declaration differs.
[GUI elements](GUI-elements) shows every widget, icon and layout with a picture.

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

## The sketch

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

## Building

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

## The demos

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
| `ElementShots` | not in the menu: saves a picture of each page of `Elements` (`TJVM_MAIN=ElementShots`), see [GUI elements](GUI-elements) |

Widgets: Button, Label, Switch, Checkbox, RadioButton with RadioGroup, Slider, Divider, Card,
LinearProgressIndicator, CircularProgressIndicator, Badge, Chip, AppBar, FloatingActionButton, ListItem,
SegmentedButton, TabBar, Snackbar, Dialog, IconButton, NavigationBar, NavigationRail, LineChart, Banner, Tooltip, Menu,
SliderRow, SwitchRow, RadioRow, KeyValueRow, Drawer, BottomSheet, MediaCard, Carousel, ScrollContainer, StatTile,
StatusBar, TextBlock, TextField, TextArea, SearchBar, TimeField, TimeKeypad, Keyboard, GestureArea, FileDialog,
WifiLoginPage. Layouts: LinearLayout, GridLayout, FlowLayout, SplitLayout, TableLayout, AnchorLayout, StackLayout,
RadialLayout. The widgets and layouts are those of
[TinyMaterialDesign](https://github.com/pschatzmann/TinyMaterialDesign), with the same names.

- **Layouts**: calculators, not widgets: they compute `Bounds` (a rectangle), which a widget takes with
  `setBounds(bounds)`. For example `new LinearLayout(area, LinearLayout.HORIZONTAL, 8).itemRect(1, 3)` is the second of
  three equal items, and `new AnchorLayout(screen, 16).rect(AnchorLayout.BOTTOM_RIGHT, 56, 56)` the place of a
  floating action button.
- **Icons**: `Icons.draw(name, x, y, w, h, color, thickness)` draws one of 14 icons (`check`, `close`, `plus`, `menu`,
  `search`, `bell`, `lock`, `bluetooth`, ...), and `signalBars`, `wifiStrength` and `battery` show a value. `IconButton`,
  `NavigationBar` (`addDestination(icon, label)`) and `NavigationRail` take the icon names.
- **ScrollContainer**: content taller than its area scrolls by a drag, with a scroll bar. A drag that starts on a
  widget scrolls, a touch that does not move is a tap on the widget; a widget that follows drags itself (a slider, a
  carousel; `wantsDrag()`) keeps them.
- **StatusBar**: the time (`StatusClock`, a `SimpleDateFormat` pattern; empty or a placeholder until the device's clock
  is set), Bluetooth, WiFi strength and the battery, and more items with `addLeft`/`addRight` (`StatusIconItem`, or a
  `StatusBarItem` of your own).
- **TimeField** and **TimeKeypad**: a time of day (24 hours); the keypad fades the keys that cannot give a valid time.
- **GestureArea**: reports taps, long presses and horizontal swipes (left: next, right: previous) of an area.
- **Canvas**: besides rectangles and text, `line`, `circle`, `fillCircle` and `arc`, and `screenshot(path, x, y, w, h)`,
  which writes a rectangle of the last frame as a BMP file through the VM's file system (on the device, to the card).

- **Keyboard**: three layouts. Letters with `shift` (one capital) and `?123`; the digits and common symbols with
  `#+=`; the other symbols. `ABC` goes back to the letters. Together they have every printable ASCII character.
- **Menu**: an item can have an icon at its right end (`Menu.Icon`, for example `WifiSignalIcon` and
  `RefreshIcon`), and `addAction` adds an item that keeps the menu open.
- **FileDialog**: the entries of a directory through `java.io.File`, folders first, with their sizes. The list
  scrolls by dragging; a tap opens a folder or selects a file; Up stops at `setRoot`. The result goes to a
  `FileDialog.Listener`. `FileDemo` starts on the card (`/sd`) on the device and in the working directory on the
  desktop.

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
