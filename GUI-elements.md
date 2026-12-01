Every element of `tinyjvm.gui`: the widgets, the icons and the layouts, each with a picture. The pictures are made by
the UiDemo sketch: `ElementShots` draws each page of the `Elements` demo and saves it with `Canvas.screenshot()`
(run the desktop program with `TJVM_MAIN=ElementShots`). The same pages are the `Elements` entry of the demo's menu,
on the desktop and on the ESP32-S3. See [GUI (tinyjvm.gui)](Desktop-GUI) for how the toolkit works.

The widgets and layouts are those of [TinyMaterialDesign](https://github.com/pschatzmann/TinyMaterialDesign), the
C++ Material Design 3 library on TinyGPU, with the same names. Its themes (color schemes, dark mode), virtualized
lists and its `App`/`Screen`/`Page` structure are not ported (see [Potential improvements](Potential-improvements)).

[Actions](#actions) | [Selection](#selection) | [Rows](#rows) | [Text](#text) | [Progress](#progress) | [Containment](#containment) | [Overlays](#overlays) | [Navigation](#navigation) | [Pages](#pages) | [Icons](#icons) | [Layouts](#layouts)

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

A radio button with a caption; a tap on the row selects it.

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

![TimeKeypad](images/gui/time-keypad.png)

### Keyboard

The on-screen keyboard: letters, digits and symbols (?123 and #+=).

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

![Carousel](images/gui/carousel.png)

### ScrollContainer

Content taller than its area: it scrolls by a drag, with a scroll bar.

![ScrollContainer](images/gui/scroll-container.png)

## Overlays

### Dialog

A modal dialog with a title, a message and buttons.

![Dialog](images/gui/dialog.png)

### Menu

A pop-up list of items; an item can have an icon.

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

![StatusBar](images/gui/status-bar.png)

### TabBar

Tabs across the top; one is selected.

![TabBar](images/gui/tab-bar.png)

### NavigationBar

The bottom navigation: icons with labels, the selected one in a pill.

![NavigationBar](images/gui/navigation-bar.png)

### NavigationRail

Navigation down the side, for wide screens.

![NavigationRail](images/gui/navigation-rail.png)

## Pages

### WifiLoginPage

WiFi selection and login: the networks, the password, Connect.

![WifiLoginPage](images/gui/wifi-login-page.png)

### FileDialog

Choosing a file: folders first, sizes, Up, Cancel and Open.

![FileDialog](images/gui/file-dialog.png)

### GestureArea

An invisible area that reports taps, long presses and swipes (left: next, right: previous).

![GestureArea](images/gui/gesture-area.png)

## Icons

### Icons

The icons of Icons.draw(), and the signal, WiFi and battery indicators.

![Icons](images/gui/icons.png)

## Layouts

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
