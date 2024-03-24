| Setting Name                   | Description                                                                                                | Default |
|--------------------------------|------------------------------------------------------------------------------------------------------------|---------|
| ENABLE_ALT_SQUELCH             | Port of optimized UV-K5 squelch system from various firmwares                                              | 1       |
| ENABLE_AM_FIX                  | Experimental port of the great UV-K5 AM fix from OneOfEleven                                               | 1       |
| ENABLE_FM_RADIO                | FM broadcast radio mode                                                                                    | 1       |
| ENABLE_KEEP_MONITOR_MODE_UP_DN | Keep monitor mode when pressing up/down keys to change frequency                                           | 0       |
| ENABLE_LTO                     | Link Time Optimization                                                                                     | 0       |
| ENABLE_NOAA                    | NOAA weather channels (always re-set the sidekeys actions from menu after modifying the available actions) | 1       |
| ENABLE_OPTIMIZED               | Compiler options to reduce binary size                                                                     | 1       |
| ENABLE_REGISTER_EDIT           | Enable the register editor. Assign a key action to use.                                                    | 0       |
| ENABLE_RX_BAR                  | Display RSSI level bar when RX                                                                             | 1       |
| ENABLE_SCANLIST_DISPLAY        | Display scanlists membership instead of empty RSSI grid in channel mode when radio not RX/TX               | 1       |
| ENABLE_SPECTRUM                | Spectrum frequency view (assign to a shortcut key to access)                                               | 1       |
| ENABLE_SPECTRUM_PRESETS        | Band presets for Spectrum mode (ENABLE_SPECTRUM required to be enabled)                                    | 1       |
| ENABLE_STATUS_BAR_LINE         | Display status bar separator line                                                                          | 0       |
| ENABLE_SLOWER_RSSI_TIMER       | Slower update rate of RSSI to reduce screen updates that cause reports of clicking around 444-446MHz       | 1       |
| ENABLE_TX_BAR                  | Display vox level bar when TX                                                                              | 1       |
| MOTO_STARTUP_TONE              | Moto XPS startup beeps                                                                                     | 1       |
| UART_DEBUG                     | UART debug output                                                                                          | 0       |

### ENABLE_ALT_SQUELCH
_Default: **ON**_  

### ENABLE_AM_FIX
_Default: **ON**_  

### ENABLE_FM_RADIO
_Default: **ON**_  
_Weight: 2.6kB_  
Enables the broadcast FM receiver chip.

### ENABLE_KEEP_MONITOR_MODE_UP_DN 
_Default: **OFF**_  
Keep monitor mode when pressing up/down keys to change frequency/memory


https://github.com/OEFW-community/RT-890-custom-firmware/assets/26873/361fa20e-5bfc-4527-bb6a-279995c27c38



### ENABLE_LTO
_Default: **OFF**_  
Link time optimization. Should yield smaller size binaries. **[Breaks RX meter and VOX](https://github.com/OEFW-community/RT-890-custom-firmware/issues/98).** 

### ENABLE_NOAA
_Default: **OFF**_
NOAA weather channels

### ENABLE_OPTIMIZED
_Default: **ON**_ 

### ENABLE_REGISTER_EDIT
_Default: **OFF**_  
_Weight: 0.5kB_  
Documentation here: [Register Editor](Register-Editor)

### ENABLE_RX_BAR
_Default: **ON**_ 
Change to 0 to disable displaying the RX RSSI indicator bar.

![image](https://github.com/OEFW-community/RT-890-custom-firmware/assets/26873/51c89cbd-657f-408e-8abe-8b1eda8d8ebc)


### ENABLE_SCANLIST_DISPLAY
_Default: **OFF**_  
_Weight: 252B_
Display scanlists membership instead of empty RSSI grid in channel mode while radio is not RX/TX

![image](https://github.com/OEFW-community/RT-890-custom-firmware/assets/26873/bacd13de-f903-4af4-b6e3-63a668b8560b)


### ENABLE_SPECTRUM
_Default: **ON**_
Enables the spectrum bars / waterfall function. Documentation [here](Spectrum).

### ENABLE_SPECTRUM_PRESETS (`` required)
_Default: **ON**_  
_Weight: 1.4kB_  
_Requires: `ENABLE_SPECTRUM`_  

### ENABLE_STATUS_BAR_LINE
_Default: **OFF**_  
Display a yellow line dividing the status bar from the rest of the UI.

![image](https://github.com/OEFW-community/RT-890-custom-firmware/assets/26873/22c0d752-9424-42b5-a085-0bb86504937c)


### ENABLE_SLOWER_RSSI_TIMER
_Default: **ON**_ 
Increases the interval between display updates. This helps with knocking-like interferences around PMR446 frequencies.

### ENABLE_TX_BAR
_Default: **ON**_ 
Change to 0 to disable displaying the TX audio level bar.

![image](https://github.com/OEFW-community/RT-890-custom-firmware/assets/26873/00c7e9c2-ab89-49d8-a033-16a3a947f913)


### MOTO_STARTUP_TONE
_Default: **ON**_ 

### UART_DEBUG
_Default: **OFF**_ 
Enables UART debug output. Useful if you pretend to develop the firmware.