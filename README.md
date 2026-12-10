# pi zero 2w alternative (dart carrier board)

a tiny carrier board for the Variscite DART-MX8M-MINI, so you can use one like a pi zero 2w. the board is 67 x 33mm, almost pi zero size.

![top of the board](images/3d_angle.png)

## why i made it

i was trying to buy some pi zero 2ws for my projects (they're lowkey the goat at like 15 bucks) but none were in stock. the cheapest ones i could find were $80-90 for a single board, and the alternatives are all $40+ right now because of the ram shortage.

then i found a warehouse dumping DART-MX8M-MINI modules on ebay for about $8.50 each. they're normally $70+. the module already has the cpu, ram, storage, wifi and bluetooth on it, but it plugs into 3 tiny connectors so you can't use it by itself. so i made a board for it.

## specs

| | this board | pi zero 2w |
| --- | --- | --- |
| cpu | NXP i.MX 8M Mini, 4x Cortex-A53 @ 1.8GHz | 4x Cortex-A53 @ 1GHz |
| ram | 1GB LPDDR4 | 512MB |
| storage | 8GB eMMC built in + microSD | microSD |
| wifi / bt | yes (needs a u.FL antenna) | yes |
| usb | 2x usb-c | 1x micro usb + power |
| gpio | 40 pin header, pi pinout | 40 pin header |
| video out | none | mini hdmi |
| size | 67 x 33mm | 65 x 30mm |
| cost | about $10 for the board + $8.50 for the dart | $15 (if you can find one) |

## what's on it

- **usb-c 1 (power / pc):** powers the board and plugs into a laptop. 5V goes thru an SS34 diode (about 4.6V) right into the dart's VBAT. the dart has its own power chip inside, so there's no regulators on this board at all.
- **usb-c 2 (usb):** for a keyboard, mouse or usb stick. it gives 5V out thru a 500mA resettable fuse so if something shorts it won't fry the board.
- **microsd slot:** Hirose DM3AT, only 1.68mm tall so it fits under the dart.
- **40 pin header:** same pinout as a raspberry pi (3.3V, 5V, GND, I2C, SPI, UART, PWM in the same spots). i checked every pin against the dart datasheet, they're all 3.3V pins and none of them are wifi, boot or emmc pins.
- **power button:** tap = on/off, hold 5s = force off.
- **dip switch for boot mode:** both off = normal boot from emmc, both on = usb flash mode if i ever brick linux.
- **red power led:** red bc green needs like 3V and wouldn't really light off 3.3V.

## how it works

![bottom of the board](images/3d_angle_bottom.png)

the dart plugs into the bottom of the board with 3 Hirose DF40HC(3.0) sockets. the dart's underside has small resistors that are almost as tall as its connector plug, so with the normal 1.5mm connector there's no room for anything under it. the 3mm version lifts it up enough that the sd slot and small parts fit underneath.

the socket and mounting hole spots come straight from Variscite's own VAR-DT8MCustomBoard DXF, like the datasheet says to do. i put everything on the drawing, checked pin 1 on each socket, then flipped it all to the bottom as one group.

everything JLC places is on the bottom so it's one-sided assembly, which is way cheaper. the header, power button and dip switch are smd on top and i solder those myself, so nothing pokes thru to the dart side.

the pcb is 4 layers. top and bottom are wires, one inner layer is ground and the other is 5V.

![pcb layout](images/pcb.png)

### schematic

the schematic is split into 5 sheets (full pdf is in [hardware/schematic.pdf](hardware/schematic.pdf)).

| sheet | what's on it |
| --- | --- |
| [power](images/sch_power.png) | usb-c 1, CC resistors, diode, VBAT cap |
| [som](images/sch_som.png) | the 3 dart sockets and every pin label |
| [usb](images/sch_usb.png) | usb-c 2, 56k CC resistors, fuse |
| [boot_debug](images/sch_boot_debug.png) | boot resistors, dip switch, power button, led |
| [gpio](images/sch_gpio.png) | sd slot and the 40 pin header |

![power sheet](images/sch_power.png)

## how to use it

1. screw 4x M2 3mm standoffs into the board and press the dart into the 3 sockets.
2. plug a u.FL wifi antenna into the dart.
3. first time only: flip both dip switches on, plug usb-c 1 into your laptop and flash Variscite's Debian Bookworm image to the emmc with NXP's `uuu` tool. then flip them both off.
4. power it from usb-c 1 and the led turns on.
5. debug console is on header pins 8 (TX) and 10 (RX) at 115200 baud, or just ssh in once wifi is set up.

the header pins are wired up, but linux still needs a device tree change before you can use them as gpio, i2c or spi. that's the next software step.

## cad / source files

this is a pcb only project, there's no 3D modeled parts. the source is the kicad 10 project in [`hardware/`](hardware/) and a full STEP of the board is in [`3d/dart-carrier.step`](3d/dart-carrier.step).

## repo

| folder | what's in it |
| --- | --- |
| `hardware/` | kicad 10 project (`.kicad_pro`, `.kicad_sch`, `.kicad_pcb`, `.kicad_prl`) and the schematic pdf |
| `production/` | `gerbers.zip`, `bom.csv` and `cpl.csv` for JLCPCB |
| `3d/` | STEP file of the board |
| `images/` | renders and schematic pictures |
| `BOM.csv` | every part with a link |

## ordering

1. upload `production/gerbers.zip` to JLCPCB (4 layers, 1.6mm).
2. turn on pcb assembly, economic, bottom side.
3. upload `production/bom.csv` and `production/cpl.csv`, then check the placement preview.
4. buy the dart on ebay, plus M2 standoffs, a u.FL antenna, a 2x20 smd header, a 2 position smd dip switch and the button (all in `BOM.csv`).

## status

design submission. ERC has 0 errors. DRC has 0 unconnected nets and 0 clearance errors, just 2 courtyard overlaps where the mounting holes sit right next to J3 (same spot as on Variscite's own board, so that's expected). JLC files are exported, but i haven't built one yet.

## how i used ai

this is my first electronics project, so i used claude as a tutor the whole way. it explained how schematics, power and usb-c work, helped me read the dart datasheet, suggested parts and checked pin numbers.

i drew the whole schematic and placed and routed the pcb myself in kicad. some of the design choices were mine too, like moving the header, button and boot switch to the top as smd parts so nothing pokes thru to the dart side, and swapping the solder jumpers for a dip switch.

## credits

- pinouts, boot settings and power limits from the Variscite DART-MX8M-MINI datasheet (Rev 1.16)
- socket and hole positions from Variscite's VAR-DT8MCustomBoard DXF
