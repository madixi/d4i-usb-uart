# Circuit and build

![Circuit schematic](images/0.8-d4i-schematic.png)

## How the signal passes through the circuit

The watch uses one DATA line for both sending and receiving. The adapter's TXD output cannot simply
drive DATA as a normal push-pull output: the watch must be able to control this line too.

Q1 and Q2 form the transmit circuit. TXD drives the gate of Q1. Its drain is pulled up through R1
and drives the gate of Q2. Q2's drain connects to DATA, and its source connects to ground.
This gives an open-drain output: Q2 either pulls DATA low or releases it.
R2 pulls DATA up to the supply. The two inversions keep the same polarity as TXD.

The receive circuit is separate: DATA drives Q4, whose output drives Q3.
Q3's drain connects to RXD. R5 pulls Q4's drain up to the supply, and R4 does the same for Q3.
All four sources connect to GND. Matching node names on the schematic mean an electrical connection.
Crossing lines without a dot are not connected.

R3 pulls ENABLE up. We measured about 1.76 V with the watch connected to our build.
This is a measurement, not a regulated voltage setting or a confirmed normal value for the D4i.

## Why we added the RX buffer

Itay Sperling's original design uses two 2N7000s for transmission, with RX connected directly
to the shared line. We used a different adapter: the CH340 HW-597. With RXD connected directly,
we received an echo of our own command but no recognised reply from the watch.

With the watch disconnected, we checked the load from the RXD input circuit.
We temporarily connected a resistor between DATA and GND, then compared the voltage with and without RXD connected.

| Temporary load between DATA and GND | RXD connected to DATA | RXD disconnected from DATA |
|---|---:|---:|
| 2.16 kohm | 1.19 V | 0.46 V |
| 954 ohm | 0.80 V | 0.22 V |

For the 954 ohm test, the supply was 3.50 V in both cases. We did not separately measure the supply
for the 2.16 kohm test. The RXD input circuit made it noticeably harder for the external load to pull DATA low.
We did not measure the RX indicator's contribution separately or trace the full internal circuit of this board.

The extra buffer moves this load from DATA to Q3's drain.
DATA is left with R2, Q2's output, and Q4's gate capacitance and leakage.
**The buffer needs two inverting stages:** the first inverts the signal,
and the second restores the polarity expected by a normal UART input.
The transmit pair Q1/Q2 and the receive pair Q3/Q4 are separate pairs of transistors.

After building the buffer, we checked both static RX states, passed loopback tests at 9600 and 115200 baud,
received the D4i version reply and downloaded the dive log. This confirms that our build worked.
We did not measure signal edges or voltage margins: we had no oscilloscope or logic analyser.
Static measurements alone cannot prove the exact cause of every earlier failure.

## Power and adapter

Our HW-597 header has these pins in order: `5V`, `VCC`, `3V3`, `TXD`, `RXD`, `GND`.
We fitted a `VCC–3V3` jumper and powered all five pull-ups from `3V3`.
The header's `5V` pin is not connected to the external circuit. There are no other power supplies.

The REALPOY seller's HW-597 listing says that this jumper selects 3.3 V operation.
The same listing shows 3V3 supplied from USB 5 V through a 220 ohm resistor and a Zener diode.
This is not a high-current regulated supply.
With the complete RX buffer and no watch connected, we measured 3.46 V.

The seller's schematic is incomplete. WCH documentation requires V3 to connect to VCC when the CH340G
runs from 3.3 V, but the seller's drawing does not show that connection. We have not confirmed that
our board matches the drawing or verified its internal connections. The jumper on our schematic therefore
describes the tested board, rather than a universal setting for every HW-597.
If your board has a different origin or wiring, check its documentation before connecting the watch.

At 3.5 V, the RX buffer resistors draw about 3.5 mA extra when DATA is high,
or 3.67 mA when DATA is low, excluding RXD. These are different states; do not add the two currents together.
Check the supply voltage under load.
DTR and RTS are not exposed on our HW-597's accessible pins, so the external circuit does not use them.

## Watch contacts

Place the D4i face up with its connector towards you. Of the two centre contacts,
the left one is ENABLE and the right one is DATA. In our build, the two outer pins touched
the points used as GND, as shown in the [contact photo](images/photos/d4i-contacts.jpg).
The two middle pins in this photo carry the signals; the two outer pins connect to GND.
This describes the points used in our build. We have not confirmed that other parts of the case connect to GND.

## Breadboard connections

**AI proposed the wiring layout. Only while preparing this publication did the author notice that
the RX buffer would fit better the other way round on the breadboard: DATA on the right, RXD on the left.**

![Breadboard, version 0.15](images/0.15-d4i-breadboard.png)

The drawings use blue for the watch's DATA wire, white for ENABLE and black for both GND wires.
These are the guide's colour choices; the contact functions match the tested build.
Check what each contact does before connecting it, rather than relying on wire colour alone.

For each numbered column, A–E are connected, and F–J form a separate connected group.
Only the lower left + and − rails are used. Do not assume that other rail sections are connected.
Follow the connection table rather than the shape of the part:
another manufacturer's 2N7000 may have a different pinout.

| Part or wire | Holes / connection |
|---|---|
| HW-597 | E1=5V, E2=VCC, E3=3V3, E4=TXD, E5=RXD, E6=GND |
| Power selection | C2–C3, white jumper; only for the board described here |
| Pull-up supply | D3 → lower left + rail, orange |
| Adapter GND | D6 → lower left − rail, black |
| Q1 | E10=S, E11=G, E12=D |
| Q2 | E18=S, E19=G, E20=D |
| Q4 | F10=S, F11=G, F12=D |
| Q3 | F18=S, F19=G, F20=D |
| Q1 source | D10 → −, black |
| Q2 source | D18 → −, green |
| Q4 source | G10 → −, green |
| Q3 source | G18 → −, white |
| TXD → Q1 | D4–D11, green |
| Q1 → Q2 | C12–D19, blue |
| DATA → Q4 | C20–G11, green |
| Q4 → Q3 | H12–G19, orange |
| Q3 → RXD | H20–D5, yellow |
| R1, 1 kohm | D12 → +; measured 956 ohm |
| R2, 15 kohm | D20 → + |
| R3, 1 kohm | D24 → + |
| R5, 1 kohm | G12–H13; G13 → +, red; measured 961 ohm out of circuit |
| R4, 1 kohm | G20–H21; G21 → +, orange; measured 954 ohm |
| Watch DATA | B20, blue wire |
| Watch ENABLE | B24, white wire |
| Watch GND | Both wires black, connected to the lower left − rail |

Our 2N7000s are marked Y2; the manufacturer is unknown.
We checked the pinout on these parts. In the drawing, Q1/Q2's flat faces point towards F,
and Q3/Q4's towards G/J. This describes our build, not the pinout of every 2N7000.

There is no direct RXD–DATA jumper.

## Checks and results

We built the circuit with USB unplugged. Before connecting the watch, we checked the supply,
static HIGH/LOW states and loopback. For a new build, first check the pinout, values and connections
with no power and no watch, then check the supply and signal levels without the watch.
Never use BREAK with the watch connected.
Remove any diagnostic DATA–GND resistors before using the circuit with the watch.

| Check | Result |
|---|---|
| First RX stage | Input 3.37 V → output 0.01 V; input at GND → output 3.48 V |
| Complete RX buffer | Output 3.42 V and 0 V in the two static states; supply 3.46 V |
| Loopback without the watch | `55 AA 00 FF` matched at 9600 and 115200 baud |
| Levels with the watch | DATA 3.12 V; ENABLE 1.76 V |
| Version request, 115200, 8N1 | TX/echo `0F 00 00 0F`, reply `0F 00 04 19 01 02 0A 1B`, correct XOR |
| Subsurface | 74 records with profiles and a 65,536-byte dump |

Voltages were measured with an ordinary multimeter in steady states. They do not show the amplitude
or shape of short UART replies. A successful loopback test does not replace a test with the watch.
All results apply to our build.

## Watch jig

[d4i-watch-jig.stl](models/d4i-watch-jig.stl) is the holder body used for the watch.
The model has been turned base down and placed at Z=0, so it opens upright.
Its shape and size are unchanged. Its X×Y×Z dimensions are about 46×24×76.63 when imported in millimetres.
The file is 156,884 bytes. SHA-256:

```text
9edb59431dbd7f1aa2814e416d9d0e2561918ebcc8b9b2a0f21b0b80fe1d7d8d
```

The STL does not reliably specify units. Before printing, check the scale in your slicer against your watch.
This package does not include tested print settings.
AlternativeDesign's Zoop Novo connector model is a different design and is not included here.

[Sources](sources.md) · [Home](README.md)
