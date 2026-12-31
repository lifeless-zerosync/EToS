# How EToS boots

My kid liked to play “business” on my wife’s old HP. I figured I’d make him something to do on it. At some point that turned into writing an operating system in Blood, and I was hauling an SSD back and forth between two laptops to find out why a Wi-Fi card wouldn’t talk to me.

If I were starting over, I’d spend a lot more time in QEMU. Here’s the path from the EFI file to a running app, including the bits I’d want somebody to point out to me.

## Where the kernel goes

The VM boots one file, `EFI/BOOT/BOOTX64.EFI`. It contains the loader, the kernel and two apps. Open `firmware/boot.blood` in the Workshop and find `load`. It asks UEFI for the framebuffer, reserves 4 MiB at `0x02000000`, then calls `fw_copy` to put the kernel there and zero the rest.

Why that address? Open `kernel.ld`. The linker has already laid out the kernel there. The loader and linker have to agree. The apps have a similar deal with `apps/program.ld`. Both use `0x02380000`, which works because only one runs at a time.

The last two firmware calls are worth reading together. `GetMemoryMap` gives us a key that identifies the current memory map. Allocating anything else can make that key stale. We finish allocating first, get the map, then call `ExitBootServices`. If the key went stale, the loader gets a fresh map and tries again, up to three attempts in all.

## The first thing I’d draw

A vertical line. Put it at the same x coordinate on every row. If it drifts sideways, check the pitch. The distance between rows in framebuffer memory can be greater than the width you see on screen.

EToS draws on a 400 × 240 canvas. Here’s the entire scale calculation from `pine/display.blood`. The helper `limit` picks the smaller value.

```blood
priv fn scale_for(w: u64,h: u64) -> u64 { return limit(w/400,h/240) }
```

At 1280 × 800, that gives you a 1200 × 720 image at 3×. To try it without booting anything, open either the Workshop or Blood Parts with Blood 0.0.28 and its native build tools installed.

```sh
cd parts/pixels
blood test --engine native
```

In `examples.blood`, change the 1280 × 800 case to 1280 × 719. Run it again. The test should fail. One missing row just cost you an entire scale factor. Change the expected result to `2` and run it once more.

## What happens when you press A

The keyboard sends `0x1E` for A and `0x9E` when you let go. In `parts/keyboard/examples.blood`, the decoder sees a press, a repeat, a release and another press. It returns `65, 0, 0, 65`. That little bit of state keeps a held key from firing twice.

In the VM, open Key Check and press A. Look at `apps/keys/keys.blood`. The app gets a pointer to a table of kernel functions. Slot 1 reads a key, slot 7 draws centered text and slot 8 puts the result on screen. Escape returns from the app. The kernel clears the app’s memory and draws Home again.

The two apps share the kernel’s privileges. The CRC in `pine/catalog.blood` catches damaged packages. Anyone who changes the code can also recalculate the CRC, so this build only runs the apps we put in the image.

## Where the x86 comes from

I wanted to see how far I could push Blood. That included the part that writes the machine instructions. Search for `fn port` in `target64/x64.blood` to see how the input and output routines get their bytes. Then look at `target64/object.blood` to see how those routines get names the linker can use.

The build still uses Python, LLVM and LLD. The full image also uses a small extension to Blood’s standard library for volatile memory access. The 22 standalone examples run on stock Blood.

## What finally helped on the laptop

For a while I was rebooting the HP just to find out a packet hadn’t made it through. The useful change was putting a receive counter next to the reason the driver rejected a frame. The counter kept climbing. The Ethernet card was doing its job.

One frame came in with flags `0x32044046`. Our driver was checking a TCP error bit on a UDP packet. We put those exact flags into a test, fixed the check and kept the IP and UDP checksum verification. The next build showed `MAC PING OK` on the HP.

That wired driver lives in the laptop build. The trick works just as well for a keyboard or a touchscreen. Save the bytes that surprised you and feed them straight to the decoder. You can test a dozen guesses before the laptop would’ve finished rebooting once.
