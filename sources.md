# Sources and acknowledgments

Thank you to Suunto for a reliable dive computer. My D4i served me from 2014 to 2026
and still works. I replaced it with a D5 only so I could recharge the battery
and download dives over Bluetooth.

Sadly, I could not download all my dives.

![My Suunto D4i showing its dive history](images/photos/d4i-dive-history.jpg)

*My Suunto D4i after many years of use. The screen shows its dive history.*

This page lists what was used in the project. Links to other people's work do not mean
that their content is covered by this repository's license.

## Original idea

- [Itay Sperling: Do It Yourself — data cable for the Zoop Novo](https://itay.cc/?p=340).
  The basic idea of connecting UART to a shared DATA line through two 2N7000 transistors,
  the 1 kΩ / 15 kΩ resistor values, the role of ENABLE, and the recommendation to use Subsurface
  without renaming the FTDI device.
  The article uses an FT232R and a Zoop Novo; our build uses a CH340 and a D4i with a separate RX buffer.
  The article's parts list incorrectly calls the 2N7000 an NPN transistor: it is an N-channel MOSFET.
- [Itay Sperling's repository](https://gitlab.com/itaysp/suunto-data-cable).
  Supporting materials for the original cable.

## Electronics

- [WCH: CH340DS1 page](https://www.wch.cn/downloads/CH340DS1_PDF.html) and
  [SparkFun's copy of the WCH document](https://cdn.sparkfun.com/assets/5/0/a/8/5/CH340DS1.PDF).
  Used for the VCC/V3 description, 3.3 V power mode, and guaranteed CH340 input levels.
  The document describes the chip, not a confirmed internal circuit for our HW-597 module.
- [onsemi: 2N7000, 2N7002, NDS7002A datasheet](https://www.onsemi.com/pdf/datasheet/nds7002a-d.pdf).
  Used to check the transistor type, package, and pin labels.
  The manufacturer of our Y2 transistors is unknown; this document does not automatically confirm their pinout.
- The seller's REALPOY HW-597 listing: board photos and circuit diagram.
  Used for the connector pin order, jumper function, and power circuit with a 220 Ω resistor and a Zener diode.
  The original URL was not saved.
  It has not been proven that the board matches the seller's drawing or that V3 is connected to VCC.

## Software and protocol

- [Subsurface](https://subsurface-divelog.org/) and its
  [manual](https://subsurface-divelog.org/subsurface-user-manual/).
  Used for importing from the dive computer, disabling time synchronization,
  forcing a download of all available dives, and saving the dive log.
- [suunto_d9.c, libdc, checked revision](
  https://github.com/subsurface/libdc/blob/43789f87c45c06249b59cce18444bb409eb661b1/src/suunto_d9.c)
  and [suunto_common2.c at the same revision](
  https://github.com/subsurface/libdc/blob/43789f87c45c06249b59cce18444bb409eb661b1/src/suunto_common2.c).
  These source files were used to check D4i support, the version request `0x0F`, memory reading `0x05`,
  and the distinction between reading the dive log and the separate command for setting the time.
  The Subsurface version used was `6.0.5841.0`.
- [libdivecomputer manual](https://www.libdivecomputer.org/manual.html).
  Used to understand the diagnostic dump; a dump is not the same as a list of all dives ever recorded.
- [Suunto D4i: dive history](
  https://www.suunto.com/en-us/Support/Product-support/suunto_d4i/suunto_d4i/features/dive-history/).
  Context for the log's limits and the difference between the history summary and individual dive profiles.

## Mechanical parts

- [AlternativeDesign: Zoop Novo connector, Thingiverse 5184406](https://www.thingiverse.com/thing:5184406).
  Considered as a mechanical example from Itay's article; it is not the D4i jig published here.
  The downloaded package credits AlternativeDesign and specifies Creative Commons Attribution, without a version number.
  Its STL and images are not included or relicensed.
- The D4i jig was designed by [madixi](https://github.com/madixi).

Measurements and experimental results are project data, not information from the sources listed above.

[Home](README.md)
