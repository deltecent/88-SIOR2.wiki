The Altair bus provides +8V unregulated on pins 1 and 51. VR1 (LM7805, TO-220) regulates this to +5V for all logic ICs. The MAX232 (U1) uses this +5V with internal charge pumps to generate the RS-232 ±10V levels — no external negative supply is needed for RS-232.

**−12V generation (UART VGG):** The COM2502 UART requires a −12V supply on its VGG pin (U2 pin 2). This is produced from the Altair −16V rail (bus pin 52) by a simple shunt (zener) regulator:

```
  Altair −16V ──► JP2 ──► R1 (130Ω) ──┬──► −12V ──► U2 pin 2 (VGG)
                                       │
                                  D1 (12V zener) ──► GND
                                       │
                                  C24 (47µF) ──► GND
```

R1 drops the difference between −16V and −12V; D1, a 12V zener from the −12V node to ground, clamps the rail at −12V; C24 filters it. **JP2** is a 2-pin jumper in series with the −16V feed — it must be installed to enable the −12V supply. If a CMOS IM6402 is fitted instead of the COM2502, the −12V rail is not required and JP2 may be left open.

C21 (47µF) and C23 (47µF) provide bulk decoupling on the +8V input and +5V output of VR1, respectively.
