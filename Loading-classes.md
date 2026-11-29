| Source | Use |
|---|---|
| `ArrayClassSource` | classes compiled into flash (`java tools/Tools.java class2header`) |
| `FileClassSource<FS>` | `.class` files on SD, LittleFS, SPIFFS (`FS` = your filesystem object) |
| `CallbackClassSource` | anything else, e.g. an HTTP download |
| `CombinedClassSource` | several of the sources above as one, in the order they were added |
| `vm.defineClass(bytes, len)` | raw bytes already in memory |
| `JarLoader` | a JAR (or ZIP) archive in memory or in a file: its classes, resources and `Main-Class` |

Sources are consulted in order. A class is loaded on first use.

### Combining sources

`CombinedClassSource` groups sources under one name. A class is taken from the first source that holds it, so a
source added earlier overrides a later one with the same class name. `sourceOf(name)` returns the index of that source
(its position in the order of `add`), or -1 when no source has the class. It fetches the class to find it, so for a
`FileClassSource` it reads the whole file. There is no limit on the number of sources.

```cpp
TinyJVM::ArrayClassSource appClasses(kAppTable, kAppCount);
TinyJVM::ArrayClassSource libClasses(kClassTable, kClassCount);
TinyJVM::CombinedClassSource all;
all.add(&appClasses);   // searched first
all.add(&libClasses);
vm.addClassSource(&all);
```

When no source has a class, `vm.lastError()` says `class not found: NAME`.

```cpp
#include <SD.h>
TinyJVM::FileClassSource<fs::SDFS> sdSource(SD);   // the root is /classes/
vm.addClassSource(&sdSource);
```

The class tree on disk is the layout the build produces: a class is at the root followed by its internal
name, so `java/lang/Integer` is `<root>java/lang/Integer.class`. The root is the directory of the tree, and it
defaults to `/classes/`; a root without the trailing `/` gets one. A program on the card therefore needs only
the tree, copied with its folders:

```
SD:/classes/java/lang/Integer.class
SD:/classes/arduino/Arduino.class
SD:/classes/Blink.class
```

`FileClassSource` reads each class file into one buffer of its own, which grows to the largest class and is then
reused, so loading a class makes no allocation (and loading hundreds of them does not fragment the heap). The
buffer is in PSRAM when the board has some. A third argument sizes it up front:
`FileClassSource<FS> source(fs, "/classes/", 32 * 1024)`. The bytes it returns are valid until its next fetch; the
VM parses or copies them before that.

On an ESP32 a card mounted with `SD_MMC` (or `SD`) is also in the POSIX file system, under its mount point, so the
classes can be read through `HostFS` and plain paths. This is how the tests ran on an ESP32-S3, with the class
library (`bin/classes`, 1,253 classes) copied to `/bin` on the card:

```cpp
#include <SD_MMC.h>
#include <TinyJVM.h>
#include "tinyjvm/HostFS.h"

TinyJVM::VM vm;
TinyJVM::HostFS libFs("/sd/bin");
TinyJVM::FileClassSource<TinyJVM::HostFS> lib(libFs, "/", 32 * 1024);

void setup() {
  SD_MMC.setPins(38, 40, 39, 41, 48, 47);  // the card's pins (here: 4-bit SDIO of the Hosyond 2.8" ESP32-S3)
  SD_MMC.begin("/sd", false);
  vm.addClassSource(&lib);
  ...
}
```

The host has the same tree in `bin/classes` (the library) and in
`examples/<Sketch>/build/classes` (a sketch). The host runner `tjvm_runner` uses `bin/classes` when no
`--classes` directory is given, so a program in that tree runs without naming it.

### JAR archives

`TinyJVM::JarLoader` opens an application archive, so one file can carry all the classes of a
program. It reads the archive from a byte array (flash or PSRAM) or from a file of an Arduino
filesystem, and reads only the parts it needs (the central directory and the entries it loads).
Deflated and stored entries are both supported.

```cpp
#include <SD.h>
TinyJVM::JarLoader jar(SD.open("/app.jar"));    // or JarLoader(kAppJar, sizeof(kAppJar))
if (!jar.valid()) Serial.println(jar.error());
jar.attach(vm);                                  // the classes are loaded on first use
jar.runMain(vm);                                 // Main-Class from META-INF/MANIFEST.MF
```

- `has(name)`, `entries()`, `read(name, data, len)` and `readText(name, text)` give access to the
  resources of the archive (for example configuration files).
- `manifestAttribute(key)` and `mainClass()` read the main section of the manifest.
- The archive must outlive the loader; the loader must outlive the VM.
- A loader that reads a file closes it when it is destroyed. The file type needs `size()`, `seek(pos)`,
  `read(buf, n)` and `close()`; a type whose copies share one handle (a `FILE*` wrapper, for example) is closed
  once, by the loader. On an ESP32 only 5 files can be open on the card by default, so open jars count.
- The jar tests run on an ESP32-S3 with their jars on the SD card (24 jars, 14.8 MB), read this way.
- Host builds: `tjvm_runner --jar app.jar --jar-main` runs the Main-Class of a JAR.

## Maven repositories

`MavenClassSource` (`src/tinyjvm/Maven.h`) loads classes from the jars of a Maven repository, when a
class is first needed. The artifacts are registered in advance, with the package prefix of their
classes; the jar of an artifact is loaded on the first class name that starts with its prefix:

```cpp
TinyJVM::MavenClassSource maven("http://192.168.1.10:8080/maven2", "/sd/cache", &sdFileSystem);
maven.add("org.apache.commons:commons-codec:1.17.1", "org/apache/commons/codec/");
vm.addClassSource(&maven);
```

- The repository is an `http://` URL (the jar is downloaded into the cache directory, once) or a
  directory of the installed file system in the Maven layout (for example a local `~/.m2/repository`,
  used in place).
- `https://` needs TLS, which the device build does not have: use a mirror on the local network over
  `http://`, or a directory.
- Dependencies are not resolved: register every artifact the program needs, with its prefix.
- The downloads go through a `.part` file that is renamed when complete, so an interrupted download
  is not used.
- The host test runner takes the same options: `--maven REPO --maven-cache DIR --maven-artifact
  COORDINATES=PREFIX`. The `java.CodecTest.maven` test loads commons-codec from a Maven-layout
  directory this way.
