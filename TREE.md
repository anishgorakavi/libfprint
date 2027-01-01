<!-- Map of the repository, detailed for the files involved in AES2665 support. -->

# TREE

libfprint, a library for fingerprint readers, with added support for the AuthenTec AES2665.
This map covers top-level directories and the AES2665 files, not every upstream source file.

libfprint/              Library source: public API (`fp-*`) and driver-facing API (`fpi-*`).
libfprint/drivers/      One driver per sensor family.
  aes2660.c             AES2660/AES2665 driver: ID table and per-model init tables.
  aes2660.h             Init tables and imaging command for the AES2660.
  aes2665.h             Init tables for the AES2665, taken from Windows driver USB traffic.
  aesx660.c             Shared AES1660/AES2660 logic: activation, finger detection, capture.
  aesx660.h             Shared constants, commands and the class structure.
libfprint/nbis/         Bundled NIST minutiae detection and matching code.
data/                   udev data and metadata.
  autosuspend.hwdb      Generated list of USB IDs that may autosuspend.
examples/               Small programs to enroll and verify without fprintd.
tests/                  Unit and device replay tests.
doc/                    API documentation sources.
demo/                   Graphical demo program.
scripts/                Maintenance scripts.
