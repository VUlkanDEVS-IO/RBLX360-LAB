# Architecture overview

The repository separates investigation from implementation.

```text
Official Android package (locally inspected; not redistributed)
        |
        v
APK / split inventory ----> DEX + manifest report
        |
        v
ELF / ABI inventory ------> ARM32 / ARM64 dependency map
        |
        v
Android API map ----------> JNI, Bionic, graphics, audio, input
        |
        v
Feasibility study --------> Xbox 360 PowerPC / XEX constraints
        |
        v
Independent native experiments (only if justified)
```

A native Xbox 360 executable cannot load Android ARM .so files directly. Any future work must define a new implementation boundary rather than pretending to translate binaries automatically.
