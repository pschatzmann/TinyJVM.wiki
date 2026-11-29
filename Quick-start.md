The tools and the board cores are described in [Installation](Installation); the build and flash steps are
in [Build and flash](Build-and-flash).

1. Put the library in your `libraries/` folder (or install from the Library Manager).
2. Write and compile Java:

   ```java
   public class Blink {
       static native int ledPin();
       static native void digitalWrite(int pin, int value);
       static int state;
       public static void loop() {
           state = 1 - state;
           digitalWrite(ledPin(), state);
       }
   }
   ```

   Put `Blink.java` in `examples/<Sketch>/`, next to the `.ino`. The build tool compiles it and embeds
   the classes it uses, in `examples/<Sketch>/build/<Sketch>/JavaClasses.h` (see [Hardware](Hardware)):

   ```sh
   java tools/Tools.java sketches <Sketch> --compile arduino:samd:mkrzero
   ```

3. Use it in the sketch:

   ```cpp
   #include <TinyJVM.h>
   #include "JavaClasses.h"

   TinyJVM::VM vm;
   TinyJVM::ArrayClassSource classes(kClassTable, kClassCount);

   static bool ledPin(TinyJVM::VM&, TinyJVM::Slot*, TinyJVM::Slot* ret) {
     ret[0].i = LED_BUILTIN;
     return true;
   }
   static bool digitalWrite(TinyJVM::VM&, TinyJVM::Slot* a, TinyJVM::Slot*) {
     digitalWrite(a[0].i, a[1].i);
     return true;
   }

   void setup() {
     vm.addClassSource(&classes);
     vm.bindNative("Blink", "ledPin", "()I", ledPin);
     vm.bindNative("Blink", "digitalWrite", "(II)V", digitalWrite);
   }

   void loop() {
     vm.runStatic("Blink", "loop");  // an uncaught exception is written to the output
     delay(500);
   }
   ```

`vm.runStatic(class, method)` calls a static no-argument method (`setup()`, `loop()`); an uncaught
exception is printed through the VM's output (the Serial port on a device) and cleared. A method that cannot be run at all (its class
or method is missing) is printed the same way, with the reason from `lastError()`. An uncaught exception that
ends another thread is reported to the logger instead (see [Diagnostics](#diagnostics)).

Examples: `examples/HelloJava` (Java blink with the Arduino API), `examples/Sensors` (analog input,
PWM, I2C and SPI from Java), `examples/PsramHeap` (allocation-heavy Java program that reports the
heap backend), and `examples/JavaSound` (Java tone played through `javax.sound.sampled` on an
arduino-audio-tools I2S output).

## Diagnostics

Failures that the Java program does not see as exceptions are reported in two ways.

- **`vm.lastError()`** gives the reason of the last failed class lookup or definition, for example
  `class not found: com/example/Missing` or `cannot link com/example/B: missing superclass com/example/A`. It is
  `nullptr` when there is no failure, and each class lookup clears it first. `vm.missingClass()` gives the class
  that could not be linked.
- **The logger** (`TinyJVM::logging`, `src/tinyjvm/Log.h`) writes messages for the VM itself: an uncaught exception
  that ends a thread, an array swap that cannot be read back (the VM stops after it), and similar. The messages go to a
  sink. On a host build the sink is `stderr`; on an Arduino build there is no sink until the sketch sets one:

  ```cpp
  void logToSerial(TinyJVM::logging::Level level, const char* text) {
    Serial.println(text);
  }

  void setup() {
    TinyJVM::logging::setSink(logToSerial);
    // ...
  }
  ```

  The examples install `TinyJVM::logging::serialSink`, which writes the messages to `Serial`.

  Only errors are compiled in by default. `TJVM_LOG_LEVEL` in the build flags sets the level: `0` nothing,
  `1` errors, `2` warnings, `3` info, `4` debug. A message above the level is not formatted. A message is cut to
  191 bytes.
