# What my build looked like

Build photos by [madixi](https://github.com/madixi): the CH340 adapter, breadboard,
and Suunto D4i in the printed jig.

The photos were taken at different stages of the work. To reproduce the build, use the
[circuit diagram and connection table](circuit.md).
In the photos, the watch's DATA wire is black, ENABLE is white, and GND wires are red and blue.
The diagrams use different colors: DATA is blue, both GND wires are black, and ENABLE is white.

## Overall view

![D4i, breadboard, and USB adapter](images/photos/d4i-build.jpg)

*The D4i in the printed jig, connected to the breadboard and USB adapter.*

## Watch in the jig

![D4i in data transfer mode](images/photos/d4i-data-transfer.jpg)

*The watch screen shows data transfer mode. Rubber bands hold the watch in the jig.*

The jig in the photos is an unfinished print: the hotend clogged during printing.

Seeing `Data Transfer` on the screen does not by itself prove that the dive log was read successfully.
The download results are given in the [build description](circuit.md#checks-and-results).

## Contacts

![Contact pins in the printed jig](images/photos/d4i-contacts.jpg)

*Fixed metal pins touch the watch contacts. The pins are not spring-loaded.*

The [jig used here is available as an STL](models/d4i-watch-jig.stl).
If you reproduce it, check the fit and contact alignment without using excessive force.

## HW-597 adapter

![Component side of the HW-597](images/photos/hw597-front.jpg)

*The component side of the HW-597 USB-UART adapter.*

![Back of the HW-597 and its pin labels](images/photos/hw597-back.jpg)

*The back of the HW-597: pin labels 5V, VCC, 3V3, TXD, RXD, and GND.*

This is the particular adapter used. Another board sold under the same name
may have a different power circuit and connections.

[Home](README.md) · [Circuit and build](circuit.md)
