![Top side.](24-ch-relay-driver-kicad-brd-r2.png)

- **JP203**: Choose the power source for this module according to the table provided below.

| Selection | Mode                                                              |
|-----------|-------------------------------------------------------------------|
| 1-2       | Module works with an external 5V power source applied to the J202 |
| 2-3       | USB bus powered                                                   |

- **J202**: Apply a 5V 500mA power source. This only applies if jumper JP203 is set to position 1 - 2.

- **JP202**: To set the outputs of this interface module at startup, use the jumper provided. If the jumper is left open, the outputs of the module will always be in the off position at startup. However, if the jumper is closed, the outputs will activate according to the user's conﬁguration. To set the startup conﬁguration, use the `STR` command.

- **J201**: USB type-C connector to establish connectivity with the PC or control device.

- **J30x**: Each output terminal comprises of four DMOS transistor outputs and one ground pin. The ground terminal is always the ﬁfth pin of the terminal and is labeled as *G* on the PCB.