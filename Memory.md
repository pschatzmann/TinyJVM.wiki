## Memory: where classes and objects live

A Java program has three kinds of data, and each has its own place:

| Data | Where | How |
|------|-------|-----|
| Class files (the compiled `.class` bytes, including the bytecode) | PROGMEM (flash), an SD card, or the network | Embedded with `java tools/Tools.java class2header`, or read through a class source |
| Bytecode of loaded classes (method code and exception tables) | Internal RAM (default), or PSRAM | `vm.setCodeInPsram(true)` selects PSRAM; on an ESP32 with PSRAM, `TJVM_PSRAM_MALLOC_LIMIT` puts it there anyway |
| Constant pools and class metadata | PSRAM on an ESP32 with PSRAM, otherwise internal RAM | `TJVM_PSRAM_MALLOC_LIMIT` (see [Class metadata](#class-metadata)) |
| Objects (instances and arrays) | PSRAM when the board has it, otherwise internal RAM | Automatic |

The interpreter does not run bytecode from flash. When a class loads, its bytecode is copied into RAM or
PSRAM, and the interpreter runs that copy. Flash keeps the class file, and the copy is what runs.

Many microcontrollers have external PSRAM. It cannot run C++ code, because the CPU executes
instructions only from internal memory or flash, so C++ code stays in internal RAM or flash. PSRAM
can only hold data. Java bytecode is data to the interpreter, so it can be stored in PSRAM, and the
interpreter runs it from there.

See the section Object heap and PSRAM below for the backends, the placement switch and the
verified targets.

## Object heap and PSRAM

Java objects (instances and arrays) live in the object heap. Class metadata and
constant pools are allocated with `malloc`/`new`, which an ESP32 with PSRAM places there too (see
[Class metadata](#class-metadata)). The bytecode of a class (the method code
and exception tables) is placed by a switch, `vm.setCodeInPsram(true)`: off by default,
it keeps the bytecode in internal RAM, which is faster to read; on, it puts the bytecode
of the classes loaded from then on in the PSRAM backends below, and in internal RAM when
there is no PSRAM.

Only the Java bytecode can run from PSRAM. C++ code cannot: the CPU executes instructions
only from internal memory or flash. The interpreter reads bytecode as data, so it works
from PSRAM. Code swapping (`setCodeBudget`) writes bytecode to files and reads it back into
memory chosen by the setting at that time, so a class may come back in a different place.

Each allocation tries these backends in order:

1. A region you give to `TinyJVM::Psram::setRegion(buffer, size)` (any memory, e.g. external SPI RAM)
2. Hardware PSRAM on ESP32 (`ps_malloc`, when `psramFound()`)
3. Hardware PSRAM on RP2350 boards built with `RP2350_PSRAM_CS` (`pmalloc`)
4. Internal RAM (`malloc`)

`TinyJVM::Psram::activeBackendName()` tells you which one is in use. The default
heap limit is 4 MB on PSRAM-capable targets and on the desktop build, and 256 KB elsewhere; change it with
`vm.setHeapLimit(bytes)`.

Compile-time knobs (define before including `TinyJVM.h`):
`TJVM_HEAP_BYTES`, `TJVM_STACK_SLOTS`, `TJVM_THREAD_STACK_SLOTS`, `TJVM_MAX_CALL_DEPTH`, `TJVM_GC_MIN_STEP`,
`TJVM_PSRAM_MALLOC_LIMIT`, and the PSRAM stack sizes (see [C stack and call depth](#c-stack-and-call-depth)).

Verified status:
- ESP32-S3 with 8 MB OPI PSRAM (Hosyond 2.8" display, N16R8, `esp32:esp32:esp32s3:PSRAM=opi,FlashSize=16M,PartitionScheme=huge_app`,
  arduino-esp32 3.3.12), run on the board: the examples (`HelloJava`, `PsramHeap`, `Sensors`, `JavaSound`, `NanoServer`,
  `UiDemo`), the host test programs and the jar tests with all classes loaded from the SD card (see [Tests](Tests)).
- RP2350 with PSRAM (`rp2040:rp2040:generic_rp2350:psramcs=GPIO0`, arduino-pico 6.4.0): `examples/PsramHeap` builds and links.
- The PSRAM region backend also runs on the host (the `.psram` tests).

Note that the RP2040 (original Pico) has no PSRAM. Its build uses internal RAM.

## Class metadata

A class that is loaded keeps its metadata in memory: the constant pool, the method and field records, the names and
descriptors, the line tables and the annotations. For programs that use large libraries this is most of the memory,
much more than the objects and the bytecode. Jackson databind (`JacksonDatabindTest`, 791 classes, 10,547 methods,
106,046 constant pool entries), measured in a 32-bit build:

| Part | Size |
|------|------|
| Java objects | 0.4 MB |
| Bytecode | 0.4 MB |
| Constant pool entries (16 bytes each) | 1.7 MB |
| Strings (constant pools, names and descriptors), once each | 0.8 MB |
| Method and class records, line tables, annotations, vectors | about 3 MB |
| Total | 6.5 MB |

Two choices keep the metadata small:

- **Constant pool entries are 16 bytes.** An entry uses only one of its text, number or resolved pointer, so they
  share 8 bytes (`CpEntry` in `src/tinyjvm/Types.h`). The inline cache of a virtual call is a separate `CallSite`
  record, made only for the method references that run.
- **Each string is kept once per VM.** The constant pool texts, class names, method and field names and descriptors
  are interned in the VM's `StringPool` (`src/tinyjvm/StringPool.h`), in 16 KB blocks. The same strings appear in
  almost every class: the 791 classes above have 87,366 of them, but only 17,438 distinct.

Together these took the program from 11.0 MB to 6.5 MB.

On an ESP32 with PSRAM, the VM routes small allocations to PSRAM as well: the core sends only `malloc` requests of
4 KB or more there, and the many small allocations of the class metadata would fill the internal RAM (a program with a
few hundred classes leaves none for Wi-Fi, which then fails with `ESP_ERR_NO_MEM`). `TJVM_PSRAM_MALLOC_LIMIT`
(default `0`) is the size from which `malloc` uses PSRAM; the VM applies it when it is created and PSRAM is found.
It applies to the whole sketch (`heap_caps_malloc_extmem_enable`). Memory that must be internal (DMA, interrupt
handlers, Wi-Fi) is requested with explicit capabilities and is not affected. `-1` keeps the core's setting, and
`TinyJVM::Psram::setMallocLimit(bytes)` changes it at run time.

Metadata cannot be swapped to a file (unlike bytecode and large arrays, see below): the records are referenced by
pointers from the whole VM.

## Out of memory

When the object heap is full after a collection, the allocation raises `OutOfMemoryError`. When a C++ allocation
of the VM fails (while a class is loaded, in the interpreter, or while an exception message is built), the VM raises
`OutOfMemoryError` too, from an object made in advance, so no memory is needed for it. This needs C++ exceptions,
which the ESP32 core and the host compilers have (`TJVM_EXCEPTIONS`); without them a failed allocation ends the
program.

A class whose superclass could not be loaded for lack of memory stays unusable: later references to it raise
`NoClassDefFoundError`, as on a JVM.

## C stack and call depth

A call from Java to Java does not use the C stack: the interpreter pushes a frame record and continues in the same
loop. Class initialization (`<clinit>`) runs the same way. Only a call from native code into Java (for example
`toString()` from `String.format`, or a lambda called from the runtime) nests the interpreter on the C stack, about
400 bytes per level on the ESP32.

The Java frames are limited by the call depth and the value stack (locals and operands):

| | Default | Board with PSRAM |
|---|---|---|
| Call depth (`TJVM_MAX_CALL_DEPTH`) | 48 on devices, 2048 on the host | 1024 (`TJVM_PSRAM_MAX_CALL_DEPTH`) |
| Value stack of the main thread (`TJVM_STACK_SLOTS`) | 2048 slots (8 KB) | 16384 slots, 64 KB (`TJVM_PSRAM_STACK_SLOTS`) |
| Value stack of each green thread (`TJVM_THREAD_STACK_SLOTS`) | 512 slots | 4096 slots, 16 KB (`TJVM_PSRAM_THREAD_STACK_SLOTS`) |

The PSRAM values are chosen when the VM is created and finds hardware PSRAM. A value the sketch defines for
`TJVM_MAX_CALL_DEPTH`, `TJVM_STACK_SLOTS` or `TJVM_THREAD_STACK_SLOTS` is kept. Libraries such as Log4j and
Logback call through more than 48 methods, so they need the larger depth.

The C stack of the Arduino loop task is 8 KB on the ESP32. The test programs on the board used at most 6.5 KB of it,
and the Log4j Core tests 7.5 KB. A sketch that runs large libraries should give the loop task more room:

```cpp
SET_LOOP_TASK_STACK_SIZE(16 * 1024);
```

## When a VM is destroyed

Destroying a `VM` frees everything it made: the objects, the classes with all their metadata, the strings, the
method handles, the value stacks, and the `java.io` files the program left open (a device can have only a few files
open: 5 on an ESP32's SD card by default). A sketch can create and destroy VMs one after another without losing
memory.

## Garbage collector

- Mark-and-sweep, non-moving, triggered when the heap reaches its threshold, or when an allocation would exceed the limit.
- Instance fields and reference arrays are scanned precisely using per-class reference maps.
- The interpreter stack is scanned conservatively: a stale value can keep an object alive, never free a live one.
- Collections only happen inside allocation. Native code that allocates several objects must keep the
  earlier ones reachable (the built-in code does this with `VM::tempRoots_`).

## Code swapping (RAM to disk)

Optional. `vm.setCodeBudget(bytes, dir)` keeps at most `bytes` of bytecode in RAM. When a class
is loaded and the budget is exceeded, the code of the least recently used classes is written to
files in `dir` and freed; a call into such a class reads its code back. Only classes none of whose
methods is running are swapped, and the `ClassInfo`/`MethodInfo` records stay in RAM. The files
go through the installed `FileSystem` (`setFileSystem`), so on a device the SD card or flash
filesystem holds them. `vm.codeEvictions()` and `vm.codeReloads()` count the swaps.

`vm.setCodeIdle(uses, dir)` also swaps out the code of classes that have not run for `uses`
calls, even when the budget is not exceeded. Classes are looked up only when first referenced
(`FileClassSource` reads them from the filesystem on demand), so a class that is never used is
never read.

Classes can also be embedded as assembler (`--asm`, see [Hardware](Hardware) for the
header and the sketch). `.incbin` is not used: Arduino does not pass the sketch's include path to
the assembler, so a relative path to the class files is not found; an absolute path works but
ties the source to one machine.

Array swapping is optional and off by default. `vm.setArraySwap(budget, dir, minBytes)` keeps at
most `budget` bytes of array payload in RAM. Arrays of at least `minBytes` (default
`TJVM_LARGE_ARRAY_BYTES`, 4096) other than `char[]` are written to files in `dir` by the collector
when the budget is exceeded, least recently used first, and read back on the next access.
Arrays referenced from the value stack or by a native temporary are never swapped out.
`vm.arrayEvictions()` and `vm.arrayReloads()` count the swaps. Because `data()` must return
contiguous elements, an array is swapped as a whole, not in blocks. The `HashMap` table is an
ordinary array and swaps like any other large one, while the entries stay in RAM. A collection
that holds reference arrays reads them back for marking, so each collection costs reads for
swapped reference arrays. Set the budget before allocating.

Not swapped: small objects on the heap (instances, strings, boxed values). The heap is a
non-moving mark-and-sweep heap whose objects are referenced by raw pointers from fields, the stack
and natives, so an object cannot be moved out without an indirection on every access.

