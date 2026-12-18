**[PT]**: Probably true/ With exceptions / Need more testing
# Some IDs information
This report is based on the info in [timurrrr/ft86](https://github.com/timurrrr/ft86), and my
own research.
## ID 0x040
- Buses: `AS`, `B`, `C`, `EC`, `PU1`
- Length: 8 Bytes
- Frequency: 100 Hz
- Activity: `IGN`, `ENG`
- Invariance:\
  `xxxxxxxx 0000xxxx xxxxxxxx 1000xxxx 00xxxxxx 00xxxxxx 00xxxxxx xxxxxxxx`

| Name | Equation | Notes |
| --- | --- | --- |
| Unknown | `d.bint(0,4)` | `IGN`: Always `0xC` except if `d.bint(4,4)=0xF` then `0xB`<br>`ENG`: Unknown. Takes all values. High oscillating graphics |
| Unknown | `d.bint(4,4)` | `IGN`: Counter `0x0 - 0xF`. Starts at 0.<br>`ENG`: Unknown. Takes all values. High oscillating graphics |
| **[PT]** Invariant | `d.bint(8,4)` | Always 0 |
| Counter | `d.bint(12, 4)` | Counter `0x0 - 0xF`. Starts at 1. |
| Engine RPM | `d.int(2,2,byteorder='little',mask=0x3fff)` |  |
| Neutral gear | `d.bint(24,1)` | **[PT]** 1 when transmission is in neutral. Probably only AT|
| Unknown | `d.bint(25,1)` | Always 0? |
| Accelerator position % | `d.int(4,1)/2.55` | **[PT]** Sometimes increases one unit, just before an increment of `d.int(5,1)` and `d.int(6,1)` |
| Accelerator position % | `d.int(5,1)/2.55` | **[PT]** Same value as `d.int(6,1)`, until you press and hold both accelerator and brake, then 0. |
| Accelerator position % | `d.int(6,1)/2.55` | Same as `d.int(5,1)`. |
| Accelerator on/off | `d.bint(56,2)` | <br>`0x0` Accelerator pedal is on<br>`0x1` Just before off->on (1 frame)<br>`0x2` Just after on->off (2 frames)<br>`0x3` Accelerator pedal is off |
| Unknown | `d.int(7,1, mask=0x3f)` | Probably related with an antipollution sytem or valve timing or ignition timing.<br>`0x3f` with `IGN`<br>Decreases gradually during cranking<br>`0x03` During coldstart<br>Increases as rpm decreases up to `0x07` or `0x08`<br>During warming increases as rpm increases and decreases as rpm increases |

## ID 0x041

- Buses: `B`, `EC`, `PU1`
- Length: 8 Bytes
- Frequency: 100 Hz
- Activity: `IGN`, `ENG`
- Invariance:\
  `xxxxxxxx 0100xxxx xxxxxxxx x010xxxx xxxxxxxx 0010xxxx xxxxxxxx 00xx0xx0`

| Name | Equation | Notes |
| --- | --- | --- |
| Unknown | `d.bint(0, 4)` | `IGN`: Always `0x8` except if `d.bint(4,4) in [0x0,0x1,0x2]` then `0x9`<br>`ENG`: Unknown. Takes all values. High oscillating graphics |
| Unknown | `d.bint(4, 4)` | `IGN`: Counter `0x0 - 0xF`. Starts at 4.<br>`ENG`: Unknown. Takes all values. High oscillating graphics |
| **[PT]** Invariant | `d.bint(8,4)` | Always 4 |
| Counter | `d.bint(12, 4)` | Counter `0x0 - 0xF`. Starts at 1. |
| Unknown | `d.int(2,2,byteorder='little',mask=0x0FFF)` | `IGN`: `d.int(2,1)=0x96`. Constant.<br>`d.int(3,1)=0x06`. Constant.<br>`ENG`: Strong correlation with rpm.<br>Probably torque-related.<br>Scale and offset unknown.<br>`d.int(3,1)=0x06` if throttle pedal off, else `d.int(3,1) in (0x07,0x08,0x09)`<br>Probably mask needs to be adjusted. |
| Unknown | `d.bint(24,1)` | 0 if rpm >= 2190, else 1 |
| Unknown | `d.bint(25,3)` | `0x2`. Constant |
| Unknown | `d.int(4,2,byteorder='little',mask=0x0FFF)` | `IGN`: `d.int(4,1)=0x6C`. Constant.<br>`d.int(3,1)=0x29`. Constant.<br>`ENG`: Strong correlation with rpm.<br>Probably torque, throttle valve or ignition timing related.<br>Scale and offset unknown.<br>Probably mask needs to be adjusted. |
| **[PT]** Invariant | `d.bint(40,4)` | Always `0x2`. |
| Unknown | `d.int(6,1)` | `IGN`: `0x00`. Constant.<br>`ENG`: Strong correlation with rpm.<br>Probably throttle valve related.<br>Scale and offset unknown. |
| Unknown | `d.int(7,1)` | `int(7,1,mask=0xC9)=0`. Constant<br>`d.bint(58,2)`is 3 at `IGN` and first stages of `ENG`. When ColdStart is stabilized and so on, is 0.<br>`d.bint(61,2)` is 0 at `IGN` and 1 from 3 seconds after `ENG`.<br>if rpm >= 1968 is also 0 and one frame short before `ENG` off, then 2 just before `ENG` off. |
| **[PT]** A/C fan clutch | `d.bint(61,1)` | 1 is engaged, 0 is disengaged<br>Compatible logs, but not tested. |

## ID 0x118

- Buses: `AS`, `B`, `EC`, `PU1`
- Length: 8 Bytes
- Frequency: 50 Hz
- Activity: `IGN`, `ENG`
- Invariance:\
  `xx1xxxxx 0000xxxx 00000000 00000xxx 00000000 010010xx 00000000 0x000x00`

## ID 0x138

- Buses: `AS`, `B`, `C`, `EC`, `PU1`
- Length: 8 Bytes
- Frequency: 50 Hz
- Activity: `IGN`, `ENG`
- Invariance:\
  `001xxxxx 0000xxxx xxxx00xx xxxxxxxx xxxxxxxx xxxxxxxx 00000000 00000000`

| Name | Equation | Notes |
| --- | --- | --- |
| **[PT]** Steering angle | `d.int(2, 2,byteorder='little') * -0.1` | Positive value = turning left. |
| **[PT]** Yaw rate | `d.int(4, 2,byteorder='little') * -0.2725` | Calibrated. Not tested. |

## ID 0x139

- Buses: `AS`, `B`, `C`, `EC`, `PU1`
- Length: 8 Bytes
- Frequency: 50 Hz
- Activity: `IGN`, `ENG`
- Invariance:\
  `xxxxxxxx 0101xxxx 00000000 11100000 00001000 00000000 xxxxxxxx 0001x0xx`

| Name | Equation | Notes |
| --- | --- | --- |
| **[PT]** Speed | $\displaystyle\frac{\pi}{200}$`d.int(2,2,mask=0x1fff,byteorder='little')`(m/s)<br>`=` | `d.int(2,2,mask=0x1fff,byteorder='little')` is the wheel speed in centesimal degrees per second multiplied by a constant `r` which can be interpreted as a *Standard wheel radius* in meter<br>Conjecture: `r` = diameter of a 215/45 17 or a 215/40 18 tyre. Not tested<br> |
| **[PT]** Brake lights switch | `d.int(4,1,mask=0x4)` | `4` is on, `0` is off. Not tested. |
| **[PT]** Brake pressure | `d.int(5,1) * 128` | Coefficient not tested. Unknown units. |
| **[PT]** Brake position (%) | `min(d.int(5,1) / 0.7, 100)` | Alternative interpretation.<br>Coefficient not tested. |

## ID 0x13A

- Buses: `C`, `EC`, `PU1`
- Length: 8 Bytes
- Frequency: 50 Hz
- Activity: `IGN`, `ENG`
- Invariance:\
  `0xxxxxxx 0000xxxx 00000000 00000000 00000000 00000000 00000000 00000000  `

| Name | Equation | Notes |
| --- | --- | --- |
| Unknown | `bint(0, 12, order='little')` | **[PT]** Values changing at high rate |
| **[PT]** Wheel speed FL | $\displaystyle\frac{\pi}{200}$`d.bint(12,13, order='little')` | As in 0x139 |
| **[PT]** Wheel speed FR | $\displaystyle\frac{\pi}{200}$`d.bint(25,13, order='little')` | As in 0x139 |
| **[PT]** Wheel speed RL | $\displaystyle\frac{\pi}{200}$`d.bint(38,13, order='little')` | As in 0x139 |
| **[PT]** Wheel speed RR | $\displaystyle\frac{\pi}{200}$`d.bint(51,13, order='little')` | As in 0x139 |

## ID 0x13B

- Buses: `B`, `C`, `EC`, `PU1`
- Length: 8 Bytes
- Frequency: 50 Hz
- Activity: `IGN`, `ENG`
- Invariance:\
  `0xxxxxxx 0000xxxx 00000000 00000000 11111111 11111111 xxxxxxxx xxxxxxxx  `

| Name | Equation | Notes |
| --- | --- | --- |
| **[PT]** Lateral acceleration | `d.int(6,1,byteorder='little') * 0.2` |  |
| **[PT]** Longitudinal acceleration | `d.int(7,1,byteorder='little') * -0.1` |  |

## ID 0x13C

- Buses: `B`, `C`, `EC`, `PU1`
- Length: 8 Bytes
- Frequency: 50 Hz
- Activity: `IGN`, `ENG`
- Invariance:\
  `xxxxxxxx 0000xxxx 000000xx 0000000x 00000000 00000000 0x000000 00000000  `

## ID 0x143

- Buses: `B`, `C`
- Length: 8 Bytes
- Frequency: 50 Hz
- Activity: SBY, ACC, `IGN`, `ENG`
- Invariance:\
  `010xxxxx 0000xxxx 00000000 00000000 00000000 00000000 00000000 00000000  `

| Name | Equation | Notes |
| --- | --- | --- |
| **[PT]** Speed | $\displaystyle\frac{\pi}{200}$`bint(24,14,order='little')` |  |

## ID 0x146

- Buses: `B`, `EC`, `PU1`
- Length: 8 Bytes
- Frequency: 50 Hz
- Activity: `IGN`, `ENG`
- Invariance:\
  `xxxxxxxx 000xxxxx xxxxxxxx 0100xxxx 00xxxxxx 000000xx 00000000 00000000  `

## ID 0x241

- Buses: `B`, `EC`, `PU1`
- Length: 8 Bytes
- Frequency: 20 Hz
- Activity: `IGN`, `ENG`
- Invariance:\
  `xxxxxxxx 0010xxxx xxxxxxxx 0000xxxx 00000000 x01000x0 00000000 00000000  `

| Name | Equation | Notes |
| --- | --- | --- |
| **[PT]** Clutch position (%) | `d.bint(40,1) / 1.28` | 100 is "clutch pedal depressed", 0 is "clutch pedal released" |
| **[PT]** Gear | `d.bint(35,3,order='little')` | 0 for N, 1—6 for gears 1–6 |

## ID 0x2D2

- Buses: `B`, `PU1`
- Length: 8 Bytes
- Frequency: 33.3 Hz
- Activity: `IGN`, `ENG`
- Invariance:\
  `xxxxxxxx 0000xxxx 0100x000 00000000 xxx00000 00000000 00000000 00000000  `

## ID 0x345

- Buses: `B`, `C`, `EC`, `PU1`
- Length: 8 Bytes
- Frequency: 10 Hz
- Activity: `IGN`, `ENG`
- Invariance:\
  `xxxxxxxx 0000xxxx 11000110 010xxxxx 01xxxxxx 00xxxxxx 1100xxxx 1xxxxxxx  `

| Name | Equation | Notes |
| --- | --- | --- |
|**[PT]**  Engine Oil Temperature | `d.int(3,1)-40` |  |
| **[PT]** Coolant Temperature | `d.int(4,1)-40` |  |

## ID 0x390

- Buses: `AS`, `B`, `C`, `EC`, `PU1`
- Length: 8 Bytes
- Frequency: 10 Hz
- Activity: SBY, ACC, `IGN`, `ENG`
- Invariance:\
  `xxxxxxxx 0000xxxx 00100111 00000000 1xxx1110 10010110 000100xx 00000000  `

| Name | Equation | Notes |
| --- | --- | --- |
| **[PT]** Air Temperature | `d.int(4,1)/2-40` |  |

## ID 0x393

- Buses: `AS`, `B`, `EC`, `PU1`

- Length: 8 Bytes
- Frequency: 10 Hz
- Activity: SBY, ACC, `IGN`, `ENG`
- Invariance:\
  `xxxxxxxx 0000xxxx 111x1xxx 0001xxxx xxxxxxxx 000000xx 00000000 00000000  `

| Name | Equation | Notes |
| --- | --- | --- |
| **[PT]** Fuel level (%) | `100 - (d.bint(32,10,order='little') / 10.23)` | Unfiltered/noisy. Not tested. |

## ID 0x6E2

- Buses: `B`, `EC`
- Length: 8 Bytes
- Frequency: 1 Hz
- Activity: `IGN`, `ENG`
- Invariance:\
  `00000000 00000000 xx001x00 xx1x1110 xx1x1110 xx1x11x0 xx1x1110 11111110  `

| Name | Equation | Notes |
| --- | --- | --- |
| **[PT]** TPMS light on | `(C >> 5)& 1` |  |
| **[PT]** Low pressure FL | `d.bit(23,1)` | The FL tire pressure is shown in yellow when this bit is set |
| **[PT]** Low pressure FR | `d.bit(31,1)` | The FR tire pressure is shown in yellow when this bit is setDitto |
| **[PT]** Low pressure RL | `d.bit(39,1)` | The RL tire pressure is shown in yellow when this bit is setDitto |
| **[PT]** Low pressure RR | `d.bit(47,1)` | The RR tire pressure is shown in yellow when this bit is setDitto |
| **[PT]** Tire pressure FL | `d.int(3,1)>> 1)*10` | Units: kPa. Has 127 a special meaning? |
| **[PT]** Tire pressure FR | `d.int(4,1)>> 1)*10` | Units: kPa. Has 127 a special meaning? |
| **[PT]** Tire pressure RL | `d.int(5,1)>> 1)*10` | Units: kPa. Has 127 a special meaning? |
| **[PT]** Tire pressure RR | `d.int(6,1)>> 1)*10` | Units: kPa. Has 127 a special meaning? |
