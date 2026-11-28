# My EPOMAKER HE30 project

I started this because I liked the HE30 and wanted a web driver I could keep using even if the manufacturer's site went away. I use this little one-handed board for games. At first I just wanted a better way to see what each key was doing, change a few binds, and back up a profile. A few months later I was debugging ADC settling, chasing USB timing, and trying to get a keyboard I'd bricked to type again.

| If you're here to… | Open |
| --- | --- |
| Configure an HE30 with its factory firmware | [Stock web driver](https://z750sasr.github.io/epomaker-he30-alternate-web-driver/) |
| Configure an HE30 running the custom firmware | [HE30 Pro](https://z750sasr.github.io/epomaker-he30-alternate-web-driver/pro/) |
| Load the preserved experimental build on an HE30 with working OEM recovery | [Recovery & firmware](https://z750sasr.github.io/epomaker-he30-alternate-web-driver/flasher/) |
| Tinker with the last working build before the disaster | [v0.28 release notes](firmware/custom/he30-v0.28/README.md) · [v0.28 source ZIP](firmware/custom/he30-v0.28/HE30-v0.28-source.zip) |
| Follow the rebuild | [HE36 Reloaded firmware](https://github.com/z750sasr/he36-reloaded) · [HE36 configurator](https://github.com/z750sasr/he36-hmkconf) |

Use desktop Chrome or Edge for a live WebHID connection. The [offline JSON editor](https://z750sasr.github.io/epomaker-he30-alternate-web-driver/json_editor/) still works with exported profiles. If your stock HE30 works and you just want to change its settings, open the stock driver and leave the firmware alone.

## How far we got

The stock driver went from remapping keys to handling the things I actually wanted to tweak between games. We got live Hall travel and RGB previews, per-key actuation and Rapid Trigger, profile backups, and advanced actions like DKS and SOCD. I added F13–F24 and extra Mac bindings because I could. The feature I came to appreciate most was staged editing. I could see what I was about to change, apply it on purpose, and have the browser read the data back.

The custom firmware took longer. We mapped all 36 Hall sensors across three ADC banks, brought up the key LEDs and five-segment lightbar, and got the board typing. Over time we added four onboard profiles with Main, Fn1, and Fn2, per-key calibration, independent Rapid Trigger press and release, NKRO with a boot-keyboard fallback, and custom Fn colors. We also got Xbox-compatible analog inputs and USB mouse bindings into the same board. The Pro driver ended up with a gamepad tester and a way to see raw ADC values on the keys.

One of the most satisfying fixes was making **Save changes** survive a real unplug and replug. Earlier builds froze during a save or came back at their defaults. By v0.19, we could save to the onboard journal and verify that the keyboard loaded the same record after a power cycle. By v0.28, mouse and Xbox USB visibility could be toggled independently, each profile had ten advanced slots, and we had cut the gamepad service workload in the compiled model. The [firmware development history](docs/firmware-history.md) has the version-by-version story and the bench notes.

![The EPOMAKER HE30 PCB on the bench](images/W_pcb.jpg)

## The 8,000 Hz rabbit hole

I used [Keyboard Inspector](https://github.com/mat1jaczyyy/Keyboard-Inspector) to see what the board actually delivered. At 8,000 Hz, the points were scattered all over the graph. We tried changes to the ADC scan loop, report scheduling, and USB interrupt handling. The higher number in the settings looked good, but I couldn't get a clean, repeatable result.

Then came v0.30. I used DeepSeek to help make a fix and flashed the resulting build without independently checking every region it could write. That was my mistake. The update overwrote the OEM recovery region, and my HE30 was bricked. The USB flasher depended on that recovery code. I eventually used a WCH-LinkE to clear read protection, which erased the remaining factory firmware. I had no usable stock image to put back.

I started the firmware and driver over from the board up. The same board eventually typed again, and that rebuild became [HE36 Reloaded](https://github.com/z750sasr/he36-reloaded). When I hit the same 8,000 Hz scatter there, I compared lower rates on the same setup. Keyboard Inspector looked consistent at 4,000 Hz and 2,000 Hz. My best explanation is that this CH32V305 board and its USB path ran out of timing margin at 8,000 Hz. [TinyUSB's WCH device notes](https://docs.tinyusb.org/en/stable/reference/device_issues.html#wch-ch32f20x-ch32v20x-ch32v30x) document a USB controller limitation for isochronous transfers. The keyboard uses HID interrupt transfers. My plots show how this setup behaved, and pinpointing the exact bottleneck would take a bus trace alongside the firmware timings.

## Where I'm leaving this repo

**v0.28 is the last working HE30 Pro build from before the disaster.** The image, source, build instructions, and test evidence are here for anyone who wants to study or extend that branch. The web flasher has a **Load v0.28 HE30 Pro** button. It needs an HE30 with working OEM recovery, and a full update replaces onboard profiles and calibration. Export each profile first and read the [flashing guide](docs/flashing.md) before starting. HE36 Reloaded has its own firmware, configurator, and recovery path.

If I were starting again, I'd map out the flash and prove the recovery path before changing anything in the USB stack. Check the linker output and the final image's write ranges every time, even for a patch that looks small. Keep a known-good image and a recovery plan you have actually tested on a spare board. I would also log ADC scans, changes ready to send, and USB transfers separately. Start with a clean 1,000 or 2,000 Hz baseline, save the captures, and compare each change the same way. I'd take the clean 4,000 Hz result I could reproduce over another night chasing the 8,000 Hz label.

To work on the site locally, run `python -m http.server 8000` from the repo root and open `http://localhost:8000`. Run `node smoke-test.cjs` and `node --test flasher/*.test.mjs pro/*.test.mjs` for the browser-side checks. [Architecture notes](docs/ARCHITECTURE.md) cover the stock driver's modules and [the Pages workflow](https://github.com/z750sasr/epomaker-he30-alternate-web-driver/blob/main/.github/workflows/pages.yml) builds the hosted site.
