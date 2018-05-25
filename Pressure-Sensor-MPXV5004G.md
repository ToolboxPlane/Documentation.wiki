### Pressure Sensor Breakout
Breakout converts 0-5V output to 0-3.3V output

### Static Pressure Calculation
P[kPa] = ((U/5V)-0.2)/0.2

1V/kPa, 0kPa = 1V

### Air Density
| Temperature in °C | Air Density ρ in kg/m³ |
|---|---|
| +30 |	1,1644 |
| +25 |	1,1839 |
| +20 |	1,2041 |
| +15 |	1,2250 |
| +10 |	1,2466 |

A temperature of 20°C is assumed.

### Velocity Calculation
v=sqrt(2*P/ρ)