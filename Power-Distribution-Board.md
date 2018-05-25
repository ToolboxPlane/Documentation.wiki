The Power Distribution Board provides Vbat, 5V and possibly 3.3V to peripherals and has the ability to monitor voltage, current and power on all these rails.

## SPI-Api
The Master sends a single command byte to the slave which sends back the response during the next clock cycle.
Possible command are:

| Command | Response |
| --- | --- |
| 0 | Status |
| 1 | Voltage VCC in mV / 128 |
| 2 | Current VCC in mA / 256 |
| 3 | Voltage 5V in mV / 32 |
| 4 | Current 5V in mA / 64 |
| 5 | Temperature in °C |
