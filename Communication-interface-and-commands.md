To conﬁgure the module and control its outputs, the user must connect to it using a serial terminal. The connection parameters for the USB module are provided below:

- **Baud rate**: 9600
- **Data bits**: 8
- **Parity**: No Parity
- **Stop bits**: 1

| Command  | Description                                                                                                                                                              |
|----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `ON=XXXX`  | Turn on pins marked as "1" in the speciﬁed parameter. The maximum allowed number for this command is `16777215`. <p>*For example*, to turn on pins 1, 3, 5, and 7, specify `XXXX` as `85`.                                                       |
| `OFF=XXXX` | Turn off pins marked as "1" in the speciﬁed parameter. The maximum allowed number for this command is `16777215`. <p>*For example*, to turn off pins 2, 4, 6, and 8, specify `XXXX` as `170`.                                                          |
| `GET`      | Return a number indicating the on/off status of each pin, with each bit representing a pin's state.                                                                   |
| `TOG=XXXX` | Toggle the state of the pins marked as "1" in the speciﬁed parameter. The maximum allowed number for this command is `16777215`. <p>*For example*: Assuming that pins 2 and 3 were in off state previously, issuing the `TOG=6` command turns them on. To turn off pins 2 and 3, repeat the `TOG=6` command.                                          |
| `CLR`      | This command will reset all 24 output pins to a low state.                                                                                                               |
| `STR`      | Save the current pin state as the default state. Once set, if the JP202 jumper is close, the system will restore all pins to the speciﬁed value in the next power cycle. |