# Changelog

## Author and license notices

- Added author `vyen`, the repository URL, and a link to the existing [Notification-Required Source License v1.0](LICENSE) to the current five FBs and two UDT sources. No change to the license terms or control logic in this update.
- Rebuilt the three V21 archives, their expanded libraries and the FlowControl integration package. The Siemens files are unchanged.
- Verified the restored FBs and XML imports in TIA Portal V21. See the [CPU test matrix](README.md#在博途中查看) for target details. The separate MotionControl UDT source was checked for an unchanged structure.

## FlowControl and PackML integration

- Added a [combined package](integrations/FlowControl-PackML/FlowControl-v0.1.4-PackML.zip) with FlowControl v0.1.4 and Siemens LPMLV2022 V1.0.0. All nine original Siemens files were verified byte for byte.
- The [wiring example](integrations/FlowControl-PackML/README.md) distinguishes a process completion pulse from PackML state completion. The Siemens library retains its V15.1 format and separate terms. Joint compilation and runtime tests are pending.

## FlowControl v0.1.4

[Global library](archives/FlowControl/FlowControl-v0.1.4.zal21) · [Migration guide and test record](docs/FlowControl-v0.1.4.md)

### Added

- Both FB2100 (LAD) and FB2101 (SCL with LAD steps) report the last interrupted step through `中断步` (Int). The matching field `o_i中断步` is appended to the original 15 UDT members.
- A stop, abort or interlock loss during a running sequence records the step. Reset clears it. A new start still begins at step 1.

### Fixed

- Stopping a paused sequence clears the pause indication in both variants. Abort preserves the existing fault and fault code.
- The interface documentation now describes `完成` as a one-scan pulse. It can trigger another instance when that instance is ready.

### Compatibility and verification

- Keep all eight inputs, rising-edge start, automatic resume when pause is released, and direct MOVE to `当前步`. No completion acknowledgement is required.
- Recompile instance DBs and check any fixed offsets and array strides after updating the UDT.
- Restored the V21 archive and compiled the two FBs and UDT with zero errors and warnings on S7-1200, S7-1200 G2 and S7-1500. Offline logic checks included 100 cycles per instance in a two-instance chain. No PLCSIM or hardware run was performed.

## 2026-07-12

- Reorganized archives, block exports, UDTs, and expanded libraries into per-library folders.
- Added FlowControl `v0.1.2` and `v0.1.3` archives, XML exports, UDT exports, and expanded libraries.
- Added MotionControl `v0.1.1` archive, XML export, UDT export, and expanded library.
- Added SingleSolCyl archive, expanded library, and LAD/SCL XML block exports.
- Kept all exported library metadata on TIA Portal / STEP 7 V21.

## v0.1.1 - 2026-07-05

- Added `FlowControl-v0.1.1.zal21` for TIA Portal V21 import.
- Added expanded `FlowControl-v0.1.1` global library files for review and version tracking.
- Added `UDT_FlowControl-v0.1.1.udt` with FlowControl interface field names updated to the `i_` input and `o_` output naming style.
- Kept TIA Portal metadata at V21 / STEP 7 Basic V21.

## v0.1.0 - 2026-07-04

- Initial Siemens TIA Portal V21 library collection.
- Added FlowControl and MotionControl archives, expanded libraries, XML block exports, and UDT source files.
