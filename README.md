# IDA Pro/Any Sigmaker for 9.X

Signature Maker Plugin for IDA Pro/Any >= 9.X. Generates byte signatures from disassembly, including support for signatures based on code/data xrefs, and lets you search for signatures directly inside IDA.

This is a fork of the original [IDA Pro SigMaker](https://github.com/A200K/IDA-Pro-SigMaker) with IDA 9.x API patches and a new RVA/xref-offset workflow layered on top (see below).

## What's new compared to the original SigMaker

The base signature generation, xref-signature search, code copy, and signature search/lookup actions are unchanged from upstream. This fork adds one new action plus a byte-offset calculator built around it:

- **Create RVA from closest XREF** (new 5th action in the dialog, alongside the original 4): place the cursor on a target address and run this instead of manually hunting for a caller to sig. It walks backwards from the cursor through the enclosing function, checking each instruction for incoming code xrefs, and skips plain jumps (`jmp`/`jz`/`jne`/...) so only `call` instructions are considered.
- **.text-preferring candidate selection**: when multiple callers are found at a given address, callers in the `.text` section are tried before callers in any other section, since those tend to make more stable long-term signatures.
- **Byte-offset calculator**: once a caller with a unique signature is found, the plugin computes `offset = targetEA - xrefDestination` and prints/copies the result as a ready-to-use `aob <signature> rva + <offset>` string, instead of just the raw signature — this saves manually subtracting addresses to get the RVA offset.
- The first candidate address that yields both a call xref and a unique signature wins; if nothing is found by the time the scan reaches the start of the function (or ~4 KB back if the cursor isn't inside a function), it reports failure instead of guessing.

## Requirements

- IDA Pro/Any Plugin SDK 9.X (only tested for 9.X, unsure if older versions work)
- Visual Studio 2022 (v143 toolset) to build from source

## Installation

Drop the built plugin into the plugins folder of your IDA installation:

```
%AppData%\Hex-Rays\IDA Pro\plugins
```

## Building from source

1. Open `IDA Pro SigMaker.sln` in Visual Studio.
2. Make sure the IDA SDK is available under `SDK/` (already included in this repo).
3. Select the configuration matching your target IDA build (`IDA Plugin (32-Bit)` or `IDA Plugin (64-Bit)`) and platform (`x86`/`x64`).
4. Build. The resulting plugin binary will be output under the matching `x64`/`Win32` build folder.

## Usage

In disassembly view, select a line you want to generate a signature for, and press
**CTRL+ALT+S**

![](https://i.imgur.com/KeeUaTG.png)

The generated signature will be printed to the output console, as well as copied to the clipboard:

![](https://i.imgur.com/5xU091M.png)

___

| Signature type | Example preview |
| --- | ----------- |
| IDA Signature | E8 ? ? ? ? 45 33 F6 66 44 89 34 33 |
| x64Dbg Signature | E8 ?? ?? ?? ?? 45 33 F6 66 44 89 34 33 |
| C Byte Array Signature + String mask | \xE8\x00\x00\x00\x00\x45\x33\xF6\x66\x44\x89\x34\x33 x????xxxxxxxx |
| C Raw Bytes Signature + Bitmask | 0xE8, 0x00, 0x00, 0x00, 0x00, 0x45, 0x33, 0xF6, 0x66, 0x44, 0x89, 0x34, 0x33  0b1111111100001 |

___
### Finding XREFs

Generating code signatures by data or code xrefs and finding the shortest ones is also supported:

![](https://i.imgur.com/P0VRIFQ.png)

___
### Creating an RVA from the closest XREF

Place the cursor on the target address (the location you want an RVA for) and select **Create RVA from closest XREF** in the action list. The plugin scans backwards through the enclosing function for the nearest `call` xref, generates a unique signature for the caller, and prints/copies:

```
aob <signature> rva + <byte_offset>
```

where `byte_offset` is the distance from the call/xref address to your target address, ready to paste into an external tool without doing the address math yourself.

___
### Signature searching

Searching for signatures works for supported formats:

![](https://i.imgur.com/lD4Zfwb.png)

Just enter any string containing your signature, it will automatically try to figure out what kind of signature format is being used:

![](https://i.imgur.com/oWMs7LN.png)

Currently, all output formats you can generate are supported.

Match(es) of your signature will be printed to console:

![](https://i.imgur.com/Pe4REkX.png)
