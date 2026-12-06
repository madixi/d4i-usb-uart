# Reading a Suunto D4i with a CH340 cable

[Русская версия](README-ru.md)

A homemade interface for downloading a Suunto D4i dive log into Subsurface through an HW-597 CH340 USB-UART adapter.
It uses a breadboard, four 2N7000 MOSFETs and five resistors. A separate receive buffer reduces the load
that the adapter's RXD input puts on the watch's shared DATA line.

**Result:** this build returned the D4i version reply and downloaded 74 dives with profiles,
plus a 65,536-byte dump of the memory range available to the library.
This does not prove that every dive from the watch's lifetime was recovered.

![Interface schematic](images/0.8-d4i-schematic.png)

## In this repository

| File | Contents |
|---|---|
| [Circuit and build](circuit.md) | Parts, wiring, power and why we added the RX buffer |
| [Breadboard drawing](images/0.15-d4i-breadboard.png) | Hole positions, resistor values and wire colours |
| [My build in photos](build-photos.md) | The breadboard, watch jig and adapter |
| [Watch jig](models/d4i-watch-jig.stl) | The holder used with this D4i |
| [Sources and thanks](sources.md) | The original project, documentation and software |
| [Terms of use](license.md) | CC BY 4.0 for our own materials and what it covers |

## Parts

| Part | Quantity | Notes |
|---|---:|---|
| HW-597 CH340 USB-UART adapter | 1 | Our adapter had VID:PID `1a86:7523` |
| 2N7000 | 4 | Q1–Q4, N-channel MOSFETs; check the pinout for your manufacturer |
| 1 kohm resistor | 4 | R1, R3, R4, R5 |
| 15 kohm resistor | 1 | R2, the DATA pull-up |
| Breadboard and jumper wires | As needed | 2.54 mm hole spacing |
| Jig and contact pins | As needed | Reliable contact with the watch's DATA, ENABLE and ground contacts |

The STL contains the jig body. This package does not specify the number or size of the contact pins,
the print material, orientation or settings. Our build used fixed pins, without springs.
Check that the watch fits and the contacts line up without using too much force.
The model is not presented as a universal connector for other Suunto watches.

## Building and using it

1. Read the [power, wiring and checks](circuit.md).
   Build with USB unplugged and test the circuit without the watch first.
2. After checking the power and signals, connect the D4i contacts as shown.
   Our watch entered `DATA TRANSFER` mode.
3. In Subsurface, open the dive computer import dialog. Select `Suunto`, `D4i`
   and your adapter's port. On our system, the port was `/dev/ttyUSB0`.
4. Turn off time synchronisation. To read all available records, enable
   `Force download of all dives` if your version has this option. Start one download.
5. Save the log to a separate XML file. Check the number of dives and make sure the profiles are there.
   Keep your previous log until you have checked the new one.

This project used Linux, Subsurface `6.0.5841.0` and libdc
`43789f87c45c06249b59cce18444bb409eb661b1`. See the Subsurface manual for
[importing dives from a dive computer](https://subsurface-divelog.org/subsurface-user-manual/#_importing_new_dive_information_from_a_dive_computer).
This build has not been tested on other operating systems or with other watch models.

## Limits

The electrical limits of the D4i contacts have not been confirmed. This circuit was tested on one set of hardware.
It is not a certified cable, and there is no guarantee that it cannot damage the watch or its dive log.
Do not apply 5 V to the watch contacts. Do not connect the outputs of separate power supplies together.
Do not fit a VCC–3V3 jumper just because another board is called HW-597: check its circuit first.

Do not use BREAK or force DATA low with the watch connected.
Do not change the wiring while powered or measure resistance on the watch while its internal battery is connected.
If anything gets hot, USB reports an error or a voltage is unexpected, unplug USB and stop.

This project is finished and is available for reading only. No support or further development is planned.
