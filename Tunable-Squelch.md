_**Configurable in main menu**_  

The squelch mode can be set in the main menu.  This setting affects what variables the radio will use to determine the squelch open/close level.  

# Modes

- RSSI (R)
- RSSI + Noise (R + N)
- RSSI + Glitch (R + G)
- RSSI + Noise + Glitch (R + N + G) 

# Levels

Overall squelch levels (0-9) can be set from the SQL Level option in main menu (or the Shortcut Key Action).  These levels affect the squelch RSSI, Noise and Glitch settings on the radio chip.  The levels 0-9 are offsets from a base value for each setting.  These base values can be tuned for your specific radio using the Squelch RSSI, Squelch Noise and Squelch Glitch settings in the main menu.

# Default settings

| Setting    | Default value  |
|------------|----------------|
| Mode       | R + N + G      |
| **R**SSI   | 94 (Hex: 0x5E) |
| **N**oise  | 68 (Hex: 0x44) |
| **G**litch | 17 (Hex: 0x11) |