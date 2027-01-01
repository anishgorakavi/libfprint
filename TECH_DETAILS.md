<!-- How AES2665 support works, how to build it, and its known sharp edges. -->

# Technical details

## What it is
libfprint with support for the AuthenTec AES2665 (`08ff:2665`), a swipe reader, added to the
`aes2660` driver. See [TREE.md](TREE.md) for the files.

## Stack
C with GLib/GObject, libgusb for USB, built with Meson and Ninja.

## Setup and commands
```sh
meson setup build -Ddoc=false -Dgtk-examples=false -Dintrospection=false
meson compile -C build      # not run in this form; `ninja -C build` was used
meson test -C build
sudo ./build/examples/enroll
sudo ./build/examples/verify
```
The build needs `meson`, `ninja` and `glib-mkenums` (Arch: `glib2-devel`). The examples write
`*.pgm` fingerprint images and `test-storage.variant` to the current directory. Delete them after use.

## Architecture and data flow
1. The ID table matches `08ff:2665` and sets `driver_data` (`libfprint/drivers/aes2660.c:48`).
2. Activation sets the sensor idle and reads its ID, sends the first init table, reads the ID,
   calibrates, then sends the second table (`libfprint/drivers/aesx660.c`, `activate_run_state`).
3. `activate_read_id_cb` picks the AES2665 tables when `driver_data` is set (`libfprint/drivers/aesx660.c:561`).
4. The driver waits for a finger, then reads image frames until one is flagged as last.
5. `capture_set_idle_cmd_cb` assembles the frames into an image, or asks for a retry (`libfprint/drivers/aesx660.c:335`).
6. libfprint finds minutiae in the image and matches them.

## Key concepts
- **Init table:** a list of USB commands that loads the sensor before use. Each is acknowledged.
- **Frame (strip):** 8 rows of the image, with its movement relative to the previous frame.
- **Session:** a 20-byte exchange started by the host. After it, the sensor encrypts images.

## Conventions
A non-zero `driver_data` in the ID table selects `alt_init_seqs` (`libfprint/drivers/aesx660.h:57`).

## Gotchas
- The driver must not start a session: it cannot decrypt images.
- Behaviour right after Windows has used the sensor, without a power cycle, is untested.
- Before the AES2665 tables existed, the AES2660 sequence timed out and left the sensor
  reconnecting in a loop until the laptop was shut down.
- Swipes under `AESX660_MIN_FRAMES` frames are rejected: a single frame crashed the program.
  This also applies to the AES1660 and AES2660.
- The device is still named "AuthenTec AES2660".
- The AES2665 tables are recorded bytes. Their meaning is not decoded.

## Testing status
`meson test`: 6 passed, 33 skipped, including driver replay tests; none covers this sensor.
On one laptop, `verify` matched twice (scores 36 and 61, threshold 20) and rejected twice
(best 9 and 6). `uncrustify` was not run.

## Where to start reading
1. `libfprint/drivers/aes2660.c`: which devices are supported and how tables are attached.
2. `libfprint/drivers/aesx660.c`: the state machines.
3. `libfprint/drivers/aesx660.h`: frame layout constants.
