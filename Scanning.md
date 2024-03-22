## Scan list management
- This firmware has 8 scanlists.  
- The current channel can be added to any scanlist using the `Ch In List X` menus.  
- The scanlist to be used can be selected in the `List To Scan` menu.  
- To ignore scanlists and scan all channels, select `*` in the `List To Scan` menu.  
- To add/remove current channel to current scanlist, use the `Toggle SList` shortcut.

## Scanning
- To start scanning, press a key mapped to the `Freq scanner` shortcut (default: long press on key `1`).  
- When scanning is in progress, use the `Freq scanner` key to change the scan list, this action will move to the next non-empty scanlist, or switch to scan all mode if all subsequent lists are empty.  
- To change the direction of current scan, use the `up`/`down` keys.  
- To force the scan to resume when the scanner stops on a signal, use the `up`/`down` keys.  
- Press any key other than `Freq scanner` or `Up`/`Down` to stop scanning.  
  - `Exit` key will restore the frequency or channel that was active before scanning started.
  - `Menu` key will restore the last frequency or channel on wich the scanner stopped.
  - Any other key will stop the scanner where it is.