## How it works

My First Chip — Half Adder by Dinesh Kumar Emmadi is a combinational half adder built in Wokwi (https://wokwi.com/projects/483522834948084737). It has no clock.

- Input ui[0] = A
- Input ui[1] = B
- Output uo[0] = Sum = A XOR B
- Output uo[1] = Carry = A AND B

Truth table (observed in Wokwi):

| A | B | Sum | Carry |
|---|---|-----|-------|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

## How to test

Set inputs A (ui[0]) and B (ui[1]) using the input switches. Observe Sum on uo[0] and Carry on uo[1] and compare with the truth table above. No clock is required; the outputs change combinationally.

## External hardware

None required beyond the Tiny Tapeout demo/dev board switches and LEDs (or equivalent) to drive A/B and observe Sum/Carry.
