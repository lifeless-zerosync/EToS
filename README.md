# EToS

My kid used to sit at my wife’s old HP and play “business.” So naturally I wrote him an operating system.

I wanted to see how much of a bare-metal x86-64 system I could write in **Blood**. That got a little out of hand. Even the tool that emits the machine instructions for port I/O, interrupt handlers and stack setup is written in Blood.

[How EToS boots](GUIDE.md) · [Downloads](https://github.com/lifeless-zerosync/EToS/releases)

![EToS Home in QEMU](Home.png)

## Inside the release

* **EToS-Workshop.zip** has the source for the offline VM build. Start at `firmware/boot.blood` to see the handoff from UEFI. The x86 instruction encoder lives in `target64/x64.blood`. The kernel and app loader are in `pine/`.
* **Blood-Parts.zip** contains 22 standalone Blood packages, each with a README, implementation and tests. They cover graphics, keyboard and controller input, touch, audio, PCI, packet parsing, the PNE app format and ELF relocations.
* **EToS-Play.zip** boots the prebuilt image in QEMU. Extract it and run `python3 -I -B play.py`. You’ll need Python 3.9+, QEMU and x64 UEFI firmware. I tested this on an Apple silicon Mac.

## Try the framebuffer math

With stock Blood 0.0.28 and the native toolchain installed, run these commands inside the extracted Workshop or Blood Parts directory.

```sh
cd parts/pixels
blood test --engine native
```

In `examples.blood`, change the 1280 × 800 case to 1280 × 719. The test should fail. A 400 × 240 canvas needs 720 rows at 3×. Change the expected result to `2` and run it again.

## Scope

The VM build runs offline and has no HP deployment tools. The two built-in apps have kernel privileges. Keep the unsigned image inside QEMU. The full build uses Python, LLVM, LLD and a local volatile memory extension for Blood 0.0.28.

The project license is undecided. Ask before reusing or redistributing the original code. Third-party licenses still apply. See [artwork credits](CREDITS.txt) and the Blood license packaged with the extension.
