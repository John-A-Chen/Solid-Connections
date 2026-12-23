# ESP32 Step Tracker

A step counter you clip to your clothes, made by our four-person team, Solid Connections. It has our own circuit board and a 3D-printed case inspired by a Tamagotchi.

![The step tracker worn on the hip](Documentation/Images/photo-device-worn-on-shirt.jpg)

[Read the full write-up on my portfolio](https://john-a-chen.github.io/projects/solid-connections.html)

## What it does

- Counts walking and running steps separately, and keeps the total when the power goes.
- Has five modes: sleep, walking, calibration, self-test and battery.
- Runs from a 9 V battery and weighs 124.9 g.

An ESP32 reads an ADXL335 motion sensor through a filter on the board and shows the count on a small OLED screen.

## How well it works

| Test | Result |
| --- | --- |
| One-minute walks and runs | within 5% of steps counted by hand |
| Changing between walking and running | up to 15% off |
| Battery reading, 6 to 9 V | within 0.2 V |
| Restarts | kept the count 10 times out of 10 |

One bug is not solved: self-test fails when the Z axis points up. It is probably the circuit, because the same code passes on other step trackers.

## Open the files

| To see | Open |
| --- | --- |
| The board in Altium | `Electronics/Altium_Project/Solid Connections/Solid Connections.PrjPcb` |
| Parts list | `Electronics/BOM/` |
| Case CAD | `CAD/Assemblies/` |
| Files to print | `CAD/Print_Exports/` |
| Photos and diagrams | `Documentation/` |

`Firmware/Vendor/` holds other people's ESP32 examples, not our work. `Archive/` holds old versions.

## License

See `LICENSE`.
