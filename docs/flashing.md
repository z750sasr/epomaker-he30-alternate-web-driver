# HE30 firmware and recovery

For a working stock HE30, use the [stock driver](../) to edit settings. This guide is for people who deliberately want to install the [experimental HE30 Pro v0.28 application](../firmware/custom/he30-v0.28/README.md) on an HE30 with working OEM recovery. [HE36 Reloaded](https://github.com/z750sasr/he36-reloaded) uses its own recovery and configurator.

## Install v0.28

1. Open [Recovery & firmware](../flasher/) with desktop Chrome or Edge over HTTPS or localhost. Close other keyboard-driver tabs and export every profile you want to keep. The full-image update replaces profiles and sensor calibration.
2. Connect the HE30 configuration interface (`19F5:FB4C`) or its OEM recovery interface (`19F5:AF22`). Select **Load v0.28 HE30 Pro**. The flasher checks the bundled application's SHA-256 against its manifest. If you choose startup polling and scanner settings, it validates and updates the factory settings record and displays the resulting image's hash.
3. Acknowledge the experimental image and review the target and hash before approving the update. When the application disconnects, the flasher waits for AF22 and retains the image. If WebHID needs access, select **Authorize recovery device**. Keep USB connected during the update.
4. The updater sends erase, write, comparison and finalization commands in order, then checks whether the application returns. With v0.28, look for **H3K28**. Leave every key released while the board learns its idle positions, then open [HE30 Pro](../pro/) to test typing, recalibrate, and restore profiles.

**Enter recovery only** requests OEM recovery without starting an update. If the application version query times out, try **Connect & enter recovery** or select AF22 directly if it already enumerates. **Check connected devices** repeats the application check after reconnect. On a failure, save the session log and check which interface is available before retrying. The page preserves the selected file when browser storage is available and requires a new review after reload or an interrupted update.

## What recovery can do

The browser sends erase and write operations only to the AF22 updater. The device's comparison reply is a status check on the expected bytes. Exported profile JSON contains settings, and the web flasher has no factory-flash readback or backup function. When OEM recovery itself is damaged, the browser cannot reach it. See the [incident and development history](firmware-history.md) for how that happened on the author's board.

The file picker supports raw `.bin` images and shows the hash and USB identity when available. The identity and file format alone cannot establish hardware compatibility. The archived [FD50 donor evidence](../firmware/reference/Zuoya-HE30-FD50-V115-20250707.json) describes a Zuoya-family image, with no evidence that it is the HE30's stock restore image. Windows updater executables cannot be flashed from the page.

The [flasher protocol](../flasher/protocol.mjs) uses the observed OEM command sequence and report sizes from the selected HID descriptor. Its browser-side tests exercise the recovery transition, strict loader replies, update order, and application verification with simulated devices. Physical validation from older experiments is recorded in the [failed-flash investigation](failed-flash-2026-11-19.md) and [onboard save handoff](onboard-save-handoff.md).
