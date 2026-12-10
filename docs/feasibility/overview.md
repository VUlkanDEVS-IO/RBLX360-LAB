# Feasibility overview

## Known architectural mismatch

- Android packages commonly include ARM32 (armeabi-v7a) and/or ARM64 (arm64-v8a) native libraries.
- Xbox 360 uses a PowerPC-based execution environment and its own executable/runtime conventions.
- Android APIs such as JNI, Bionic, Binder, EGL, Surface and Android lifecycle services are not native Xbox 360 APIs.
- The console has a constrained shared memory budget and a different graphics stack.

## Research questions

1. Which native ABIs and Android APIs are actually present in a specific official app release?
2. Which client functions are tightly coupled to Android framework services?
3. Can any independent subset be implemented with native Xbox 360 APIs?
4. What are the CPU, GPU, memory, network and service feasibility limits?
5. Is a legally and technically viable client implementation possible without proprietary source?

## Initial conclusion

No direct APK-to-XEX conversion path is established. The first deliverable should be a reproducible dependency and feasibility report, not a launcher that claims to run Roblox.
