# Roadmap

This roadmap describes research milestones, not completed capabilities.

## Phase 0 — Public research foundation
- [x] Public repository and initial documentation
- [x] Branding and requested DARKZZ credit
- [ ] Confirm maintainers and contribution policy
- [ ] Establish issue labels and review process

## Phase 1 — Android package inventory
- [ ] Record official package version, splits, package ID and SDK metadata
- [ ] Inventory native libraries by ABI (ARM32 / ARM64)
- [ ] Record local SHA-256 hashes
- [ ] Inspect ELF headers, SONAMEs, DT_NEEDED and exported symbols
- [ ] Map DEX entry points and JNI registration
- [ ] Publish reproducible metadata-only reports

## Phase 2 — Platform dependency map
- [ ] Map Android APIs used by the client
- [ ] Map Bionic / linker assumptions
- [ ] Map EGL, GLES, Vulkan and surface lifecycle requirements
- [ ] Map audio, input, storage, threading and networking dependencies
- [ ] Separate confirmed facts from hypotheses

## Phase 3 — Xbox 360 feasibility
- [ ] Document Xbox 360 PowerPC execution environment
- [ ] Research XEX format and lawful homebrew development constraints
- [ ] Compare memory, CPU, GPU and API requirements
- [ ] Define a minimal independent native XEX proof-of-concept
- [ ] Publish a go / no-go report

## Phase 4 — Independent prototypes (only if feasible)
- [ ] Portable platform abstraction interfaces
- [ ] Input and audio experiments
- [ ] Graphics translation experiments
- [ ] Networking and TLS feasibility study
- [ ] Performance and memory profiling

## Non-goals
- Claiming APK-to-XEX conversion is straightforward
- Shipping proprietary Roblox code or extracted assets
- Circumventing authentication, anti-cheat, DRM, or console security
- Claiming compatibility before reproducible tests exist
