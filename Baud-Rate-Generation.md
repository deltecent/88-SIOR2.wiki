```
X1 (1.2288 MHz)
     │
     └──► U5 Counter A (clocked directly at 1.2288 MHz)
               │
               ├─ Q0 (pin 3) ──► UNCONNECTED (614,400 Hz, not needed)
               ├─ Q1 (pin 4) ──► B19200 (307,200 Hz = 16 × 19,200)
               ├─ Q2 (pin 5) ──► B9600  (153,600 Hz = 16 × 9,600)
               └─ Q3 (pin 6) ──► B4800  (76,800 Hz = 16 × 4,800)
                                    │
                                    └──► U5 Counter B (clocked by B4800)
                                              │
                                              ├─ Q0 (pin 11) ──► B2400 (38,400 Hz)
                                              ├─ Q1 (pin 10) ──► B1200 (19,200 Hz) ──► U4 CLK
                                              ├─ Q2 (pin 9)  ──► B600  (9,600 Hz)
                                              └─ Q3 (pin 8)  ──► B300  (4,800 Hz)

B1200 (19,200 Hz)
     │
     └──► U4 (74LS161, divide by ≈11) ──► B110 (≈1,745 Hz ≈ 16 × 109 baud)
               Reload at count 12 via U3 Gate C feedback (preset = 2)
```

SW2 (8-position DIP switch) selects one of these eight baud rate clocks. The selected clock drives the **CLK** net, which connects to both RC (pin 17, Receiver Clock) and TC (pin 40, Transmitter Clock) of the UART (U2).

**SW2 Baud Rate Selection:**

| SW2 Position | Baud Rate |
|:------------:|-----------|
| 1            | 19,200    |
| 2            | 9,600     |
| 3            | 4,800     |
| 4            | 2,400     |
| 5            | 1,200     |
| 6            | 600       |
| 7            | 300       |
| 8            | 110       |
