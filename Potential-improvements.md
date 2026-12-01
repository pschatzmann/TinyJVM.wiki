Known limits and the changes that would address them. None of them blocks the examples that run today.

## Named time zones and `java.time`

`java.util.Date`, `Calendar`, `TimeZone` and `SimpleDateFormat` work with fixed offsets (UTC, `GMT`, `GMT+hh:mm`) and do
not use `java.time`, so the NanoServer closure is 912 KB instead of 1.8 MB. The cost: named zones such as
`Europe/Berlin` (and daylight saving time) map to GMT. `String.format` with a date conversion (`%t`) still uses
`java.time` (`StringFormatter`), so a program that formats dates that way embeds it. `FileChannel.open` is not
provided (it reached `java.nio.file` and so `java.time`); `Files.newByteChannel` opens the same channels.

## Classes loaded by name from C++

The embedding follows the class references of the program's own class files. Classes that the VM loads by
name from C++ (the `findClass` and `invokeStatic` calls in `src/`) are not followed. The build tool embeds
`java/lang/CaseInsensitiveOrder`, which every program needs, and nothing else; the list is `RUNTIME_CLASSES` in
`java tools/Tools.java sketches`. Adding the regex or stream classes to the list would embed about 700 classes into
every sketch, so it should be a per-sketch decision, or the list should be generated from what each program uses.

## Class data and jars from the SD card

A large program can keep its classes and jars on an SD card and load them with `FileClassSource` and `JarLoader`,
instead of embedding them; this runs on an ESP32-S3 (see [Tests](Tests)). `java tools/Tools.java sketches` already
writes the class tree of each sketch (`build/classes`), which can be copied to the card as it is. Still to do: a
per-sketch build option that leaves the classes or the dependency jars out of the firmware and loads them from the
card, and a way to copy them to the card without taking it out of the board.

## Memory of large programs

Class metadata is most of the memory of a program with many classes (see [Memory](Memory)). Two steps have been
taken (16-byte constant pool entries, and the strings once per VM). Log4j Core with a properties file
(`Log4jPropertiesTest`, about 8.5 MB) is still more than the 8 MB of PSRAM of an ESP32-S3. Next steps:

- A build option to drop the line tables (0.24 MB for Jackson databind); stack traces would have no line numbers.
- Smaller method records (68 bytes each in a 32-bit build): move the fields that few methods use (annotations,
  signatures, the native binding) out of the record.
- The C stack: the loop task of the ESP32 has 8 KB, and the Log4j Core tests need 7.5 KB of it. The rest of the
  stack use is before any nesting (the VM's setup and the class loading path), which could be made smaller, or the
  VM could run on a task with a larger stack.

## Library gaps

- `java.util.HashMap` iteration order differs from the JDK for maps with many keys that share their low bits
  (see [Supported Java](Supported-Java)).
- `java.text.Normalizer` handles only ASCII text, so a non-ASCII SCRAM password fails (see [Tested libraries](Supported-Java)).
- The Arduino network backend applies no socket options, and binds the wildcard address only (see
  [Networking](Networking)).
- `Double.toString` and string concatenation print a `double` with at most 15 significant digits, where the JDK prints
  the shortest text that reads back as the same value (up to 17), e.g. `3.14159265358979` for `Math.PI`.

## GUI (tinyjvm.gui)

The widgets and layouts of [TinyMaterialDesign](https://github.com/pschatzmann/TinyMaterialDesign) are ported (see
[GUI elements](GUI-elements)). Not ported:

- **Themes**: the colors are the Material 3 baseline light scheme (`Colors`); TinyMaterialDesign's color schemes,
  seed colors and dark mode are not available.
- **Virtualized lists**: `ScrollContainer` keeps every item as a widget; TinyMaterialDesign can create the items of
  a long list on demand while it scrolls.
- **App, Screen and Page**: the structure of a TinyMaterialDesign program (pages with a navigator, fixed widgets
  over a scrolling screen) maps to `Gui.run`, `Gui.show` and `Gui.setOverlay` here, not to classes of their own.
- **LineChart**: several series and a rolling window of the last values are supported; TinyMaterialDesign's
  reference lines (thresholds), gaps for missing values and fixed value scales are not.
- The fonts are three sizes of one typeface (body, title, headline).

## Build and test

- Hardware: the examples, the host test programs and the jar tests run on an ESP32-S3 with PSRAM (see [Tests](Tests)).
  Not run on a board yet: the network client side (connect, DNS, TLS) and the network tests (they need the board
  to join WiFi first), the Arduino network backend, the time zone data (`TJVM_WITH_TZDB`), the Maven class source,
  audio output and devices on I2C or SPI, and the other boards (RP2040, RP2350, nRF52, SAMD, an ESP32 without PSRAM).
  The sketches compile for the boards in [Build and flash](Build-and-flash).
- `src/tinyjvm/Tls.h` keeps its connections in a static table, shared by all VMs; whether a connection a program
  leaves open is released with its VM has not been checked.

## Newer class-file versions (Java 17 and 21)

The VM accepts class files up to major version 55 (Java 11). Newer programs need:

1. **Version gate and unknown attributes** (hours): raise the cap, and check that attributes the VM does not use
   (`PermittedSubclasses` for sealed classes, `Record`) are skipped.
2. **Records** (a day or two): add `java/lang/Record`, and the `ObjectMethods` bootstrap that javac uses for
   `toString`, `equals` and `hashCode`. Confirm which bootstrap javac emits for the case being supported.
3. **Pattern-matching `switch`** (a day or two): `SwitchBootstraps.typeSwitch` and `enumSwitch`, and `MatchException`.
4. **Library APIs** (the largest part, open-ended): a program compiled with `--release 17` or `21` links against
   the newer JDK API, so `List.of`, `Map.of`, `String.isBlank` or `Stream.toList` compile, and then fail at run
   time with `NoSuchMethodError` because the library is Java 8 based. Decide which subset to target.
5. **Tooling**: compile sketches and tests with `--release 17` or `21`, together with items 1 to 4.

Start with items 1 and 2 and one sample program that uses records, then measure what fails next.
