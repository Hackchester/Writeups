---
title: "Print Bait Ooh Ha Ha!"
author: "Brightshades"
date: 2026-12-05
categories: ["Misc", "TUCTF 2026"]
tags: ["3D Printing"]
partial_solve: false
used_ai: false
---

## The Challenge

>An employee at a fortune 100 company has been periodically visiting the companies 3D printing lounge the past week. The companies security team was tipped that this individual may be a possible insider threat trying to exfiltrate company secrets to its competitor across the street. We need your help in finding out what this employee was doing on one of the identified printers.

I do enjoy Misc challenges, and this is one of only two misc challenges for this CTF (the other being a game where you can deplete your time to give it to your teammates, or just send it to yourself to double your time). "3D printing" seems to be the main theme here, especially given the title also containing the word print.

## Recon: Marlin

We connect to the challenge and we're greeted with a shell and the words:
```
start
echo: Marlin 2.1.2
```
`ls` doesn't work, `echo` doesn't work, so this clearly is something custom rather than a unix shell. Given what we know about the challenge, we are likely inside a 3D printer.

Searching for Marlin gives:
> Marlins are fish from the family Istiophoridae, which includes between 9 and 11 species, depending on the taxonomic authority.

Searching for Marlin 2.1.2 gives:
> Marlin Firmware: Open source motion control and UI for RepRap 3D printers

This is almost certainly what we're looking for. And with a bit more searching we can find G-Code, the language that's used to program the printers. The main website also contains a long list of all of these codes.

After a couple of tries, we find that quite a lot of these commands return "Unknown command". While we could set up a script to check all of them, quite a few of these commands reference an SD Card. If I was going to be storing secrets, it would probably be on something like that. Usually, the most important commands are shorter, and use smaller numbers. If we order the commands alphanumerically, the first commands to talk about SD Cards are:
```
M20: List SD Card
M21: Init SD card
M22: Release SD card
M23: Select SD file
M24: Start or Resume SD print
```

M20 seems like the obvious one to start off with, as it shouldn't edit or change anything.

```
Begin file list
Wrench.GCO
3dbenchy.GCO
rocky.GCO
PROJ_HAILMARY_REV_15c.GCO
PROJ_ELROND_v3.GCO
HSG_ENCL_v3_FINAL.GCO
End file list
ok
```
Well, this is interesting: we have six files, three of which are in all caps and sound very important. But just as a quick test, let's try out rocky using `M23 rocky.GCO`.

```
echo:Now fresh file: rocky.GCO
File opened:rocky.GCO
File selected
```

Then run it with `M24`.

```
FLAVOR:Marlin
;TIME:994
;Filament used: 0.231106m
;Layer height: 0.2
;MINX:104.876
;MINY:106.135
;MINZ:0.2
;MAXX:129.602
;MAXY:129.303
;MAXZ:19.6
;TARGET_MACHINE.NAME:Creality Ender-3 Pro
;Generated with Cura_SteamEngine 5.10.2
; Ender 3 Custom Start G-code
G92 E0 ; Reset Extruder
M190 S60 ; Heat bed first to allow thermal expansion
G28 ; Home all axes
M420 S1 Z2 ; Load saved mesh from EEPROM, fade leveling out by 2mm
M104 S210.0 ; Start heating hotend
G1 Z5.0 F3000 ; Move Z Axis up a bit during heating to not damage bed
M109 S210.0 ; Wait for hotend target temperature
G1 Z2.0 F3000 ; Move Z Axis up little to prevent scratching of Heat Bed
G1 X0.1 Y20 Z0.3 F5000.0 ; Move to start position
...
```

This goes on for about 5 minutes. Unfortunately, nothing in the stream of instructions says anything about a flag; it's highly likely that we're going to need to actually print these files.

## Downloading, Printing and Solving

Downloading all of these isn't too difficult. We just need to set up a connection and then save the stream to a file. For this example I'm using rocky, but during the actual challenge I used the three all caps files.

```python
import socket
import random

filename = "rocky"

with open(f"{filename}.gcode", "ab") as f:
    Socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    Socket.connect(("chal.tuctf.com", 30003))
    Socket.sendall(f"M23 {filename}.GCO\nM24\n".encode())
    while True:
        data = Socket.recv(1000000000)
        if not data:
            break
        f.write(data)
    Socket.close()
```

Now while that's downloading, we need to acquire a 3D printer. The Creality Ender-3 Pro seems to be the one we're supposed to use; however, they cost at least £150 and take at least two working days to ship. I'm sure the university has some 3D printers, but whether I'll be allowed to borrow one is another matter entirely.

Luckily, there are some virtual 3D printers online. I used [printpilothq](https://www.printpilothq.com/app), but I'm sure there are others.

Once our files have finished downloading, we can load and write down the output printed by each of the three files. While they are mirrored, reading it all backwards and then piecing them together gives us our flag!

## Flag

![A picture of rocky, not the flag](../../assets/2026/PrintBait/Rocky.png)

TUCTF{r3DW1r3...REDACTED}
