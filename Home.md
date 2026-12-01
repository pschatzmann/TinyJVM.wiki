TinyJVM is a small, header-only Java bytecode interpreter for microcontrollers. The chapters below are the documentation; the source is in the [main repository](https://github.com/pschatzmann/TinyJVM), and the Java API is in the [Javadoc reference](https://pschatzmann.github.io/TinyJVM/api/).

**Getting started**

1. [Installation](Installation) - JDK 11+, CMake, a C++ compiler, arduino-cli and the board cores
2. [Build and flash](Build-and-flash) - Run the tests, build the sketches, the desktop programs, and flash a board
3. [Quick start (Arduino)](Quick-start) - Write your first Java program for a board

**Documentation**

- [Loading classes](Loading-classes) - Embedding classes, class sources, SD card and JAR archives
- [Memory](Memory) - Where classes, bytecode and objects live, the object heap and PSRAM, class metadata, out of memory, the C stack and call depth, the garbage collector and code swapping
- [Hardware](Hardware) - Binding C++ functions to Java `native` methods, the Arduino API (pins, PWM, SPI, I2C, `delay()`) and audio output
- [Networking](Networking) - java.net on the BSD sockets or the Arduino network classes, the NanoHTTPD server on the host and TLS
- [Supported Java](Supported-Java) - Supported Java packages and language features, green threads and the third-party libraries that run on TinyJVM
- [GUI (tinyjvm.gui, desktop and ESP32-S3)](Desktop-GUI) - Widgets written in Java on a small C++ device layer, the launcher, the file dialog and WiFi
- [GUI elements](GUI-elements) - Every widget, icon and layout of tinyjvm.gui, with a picture
- [Tests](Tests) - The host test suite (CTest), and the test runs on an ESP32-S3
- [Java class library](Java-class-library) - The embedded Java class library
- [Potential improvements](Potential-improvements) - Known limits and the changes that would address them
