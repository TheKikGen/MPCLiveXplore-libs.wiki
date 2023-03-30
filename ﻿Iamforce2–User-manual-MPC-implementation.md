# ﻿Iamforce2 – User manual

(c) TheKikGen, 2023

## MPC implementation

|**MPC key combination**|**Function**|**Akai Force key or action**|
| :-: | :-: | :-: |
|SHIFT||SHIFT|
|TAP||TAP TEMPO|
|MENU||MENU|
|REC||REC|
|MAIN||MATRIX|
|SHIFT + MAIN||LOAD|
|STOP||STOP ALL|
|SHIFT + STOP||STOP|
|UNDO||UNDO|
|PLAY||PLAY|
|OVERDUB||SAVE|
|COPY||COPY|
|QLINK|_For MPC having only 4 knobs, you must_| KNOBS |
||_first touch a knob, and press the QLKINK button_| |
||_to switch between banks 1-4 and 5-8._| |
|NOTE REPEAT||ARP|
|16 LEVEL||NOTE|
|ERASE||EDIT|
|FULL LEVEL||MIXER|
|PLAY\_START||LAUNCH|
|SHIFT + PAD||SELECT PAD|
|BANK C||STEP SEQ|
|BANK D||CLIP|
|BANK A/B||ASSIGN A/B|
|MINUS|_Navigation pads mode_||
|PLUS|_Column and solo - mute mode_||
|PLUS + MINUS|_Change solo/mute/stop clips/rec arm_||

### Pads navigation mode : MINUS key + PAD

|LAUNCH 1|FIRST SEQ|PREV SEQ|NEXT SEQ|
|:---:|:---:|:---:|:---:|
|LAUNCH 2|LAST SEQ|LEFT|RIGHT|
|LAUNCH 3|UP|QUADRAN 1|QUADRAN 2|
|LAUNCH 4|DOWN|QUADRAN 3|QUADRAN 4|

### Columns modes : PLUS + PAD

_Holding **PLUS** and press **MINUS** will cycle between modes SOLO (blue) MUTE (orange) STOP CLIP (green) REC ARM (red)_

|Select TRACK 1 | 2 | 3 | 4 |
|:---:|:---:|:---:|:---:| 
|Select Mode track 1| 2 | 3 | 4 |
|**Select TRACK 5** | **6** | **7** | **8** |
|Select Mode track 5| 6 | 7 | 8 |

### IamForce Midi Control Change list

You can control some of the Force functions and special macros with Control Change commands from any midi controller connected to your MPC.  To do that, you need to send a specific CC#/parameter value event and route it to the on channel 16 of the "TKGL Midi_(controller name)" midi out port.
When the CC parameter value is : 
* 0   : that will send an "off" event (ex : button released)
* 1   : that will send on/off events (ex : button pressed and released)
* 127 : that will send a "on" event (ex : button pressed)

|CC# on channel 16 | Allowed parameters | Function|
|:---:|:---:|:---:|
|0| on, off, on-off |PLAY|
|1| on, off, on-off |REC|
|2| on, off, on-off |STOP|
|3| on, off, on-off |TAP|
|4| any value > 0 | Next sequence macro |
|5| any value > 0 | Previous sequence macro |
|6| any value > 0 | First sequence macro |
|7| any value > 0 | Last sequence macro |
|8| on, off, on-off |ARP|
|9| on, off, on-off |UNDO|
