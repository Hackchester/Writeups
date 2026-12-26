---
title: "Couch Potato"
author: "Brightshades"
date: 2026-12-19
categories: ["Misc", "BackdoorCTF 2026"]
tags: ["Teletext", "IR Sensors"]
partial_solve: false
used_ai: false
---

## The Challenge

>Last night Grandpa was watching Avengers: Doomsday on TV. During the ad break he got bored, grabbed the remote and went poking around Teletext, and he swears he saw the flag on "that page with the hidden bit". Now he can't remember which page.
>
>Luckily his paranoid grandson had a logic analyser on the IR receiver and the HDMI cable, and a capture card recording Teletext the whole evening. He even dug out the TV's service manual.
>
>Find what Grandpa was looking at while Doom took a commercial break.
>
>Flag format: flag{...}, all lowercase.

Misc is as varied as always. Aside from "TV", some key words seem to be "IR Receivers" and "Teletext". We're also given three files: teletext.t42, remote_codes.txt and living_room.sr

## Recon: What are these files?

The easiest file to open would be the text file.

```remote_codes.txt
GRANDVISION 21" CTV  --  SERVICE MANUAL  --  SECTION 7.3
Remote control RC-21T (RC-5 protocol, 36 kHz)
----------------------------------------------------------
System 0 (TV)                     System 2 (Teletext decoder)
  cmd  key                          cmd  key
  0-9  digits                        41  HOLD   (freeze page)
   16  VOLUME +                      43  SIZE   (double height)
   17  VOLUME -                      44  REVEAL (show concealed)
   32  PROGRAMME +                   45  MIX
   33  PROGRAMME -                   46  CANCEL
   60  TEXT
   55  RED     (Fastext)
   54  GREEN   (Fastext)
   50  YELLOW  (Fastext)
   52  CYAN    (Fastext)

Note 7.3.4: Teletext keys are transmitted with system address 2.
Note 7.3.5: PROGRAMME and Fastext keys operate the TV as normal and
            are also forwarded to the active HDMI source via CEC
            <User Control Pressed>.
```

This seems to be a translation table between numbers and instructions.

The word Teletext appears once again and one of the prime examples of it would be Ceefax, which I only know as it appears in Count Binface (a satirical politician)'s manifesto. It's essentially an early version of a website you can access from your TV. Most Teletext services have shut down these days, and so they've now mostly been digitally archived as `.t42` files. There are many pieces of software that can emulate `.t42` files, and the easiest one would be this website here: https://teletext-weld.vercel.app/

So that's two out of the three files identified. The last is the `.sr` file. My file manager identified it as a compressed folder, so I uncompressed it to get two text files and three binary files. One of the text files contains nothing, the other contains this:

```metadata
[global]
sigrok version=0.5.2

[device 1]
capturefile=logic-1
total probes=2
samplerate=100 kHz
total analog=0
probe1=IR
probe2=CEC
unitsize=1
```

Sigrok is a word which catches my eye. Searching up: "How to read Sigrok SR file" directs me to a piece of software called Pulseview.

## Recon: Investigating the files

Loading the `.t42` file into the website immediately takes us to an index screen.

![The index screen](../../assets/2026/CouchPotato/Index.png)

The Late Night Quiz and Stars seem to be in a different colour, Late Night Quiz is earlier so we'll look at it first.

![The Quiz Screen](../../assets/2026/CouchPotato/Quiz.png)

None of the colours except red do anything. Red takes us to page 7E1, which has an automatically rotating carousel of 24 different screens starting from 0, with the words "Press REVEAL". This is probably the "page with the hidden bit". Pressing the reveal button shows that each of the 24 screens has something different on it. Some have an entire flag in text; some have half of a flag made from white squares; and some have nothing at all.

From here I firstly tried all the flags which are entirely on one screen. Unfortunately, none of those work, so it's likely that we're going to have to piece together exactly which two screens Grandad saw. None of the other channels have anything useful, and the Stars page only contains another fake flag. At this point, I felt like I was going to have to look elsewhere.

After downloading Pulseview, we can open up the `.sr` file. We get an interface which shows IR and CEC signals.

![The initial Pulseview Screen](../../assets/2026/CouchPotato/Pulseview.png)

We can then set a signal decoder, and so we choose the RC-5 protocol. This translates the IR signals into Command Numbers.

![A decoded set of signals](../../assets/2026/CouchPotato/Decoded.png)

Noting these all down, we get:
```
Command 16 x6 
Command 32
Command 60
Command 54
Command 5 x7
Command 2 x2
Command 55
Command 41
Command 44 x2
Command 41
Command 43 x2
Command 41
Command 44 x2
Command 41
Command 17 x7
```

Which we can then translate using the remote_codes.txt to get:

```
Volume Up x6
Programme +
TEXT
Green
555, 555, 522
Red
Hold
Reveal x2
Hold
Double Height x2
Hold
Reveal x2
Hold
Volume Down x7
```

So we can gather that the events went like this: 
1. Grandad turns up the volume, changes TV channel, then turns on Teletext mode.
2. He presses the green button to go to a fake set of flags, then goes to page 555 (the horoscope page) twice.
3. He goes to page 522 (the quiz), presses red to go to the answer section, the carousel then starts automatically rotating.
4. Grandad stops the carousel with the hold button, and then presses the reveal button to show part of the flag.
5. He presses the reveal button again to hide everything and then presses hold to let the carousel continue.
6. He then changes the height of the screen
7. He then repeats the part 5 again to see the next part of the flag.
8. He then reduces the volume seven times.

What we need to do is find out what Grandad saw, so we need the exact times that Grandad paused the carousel. Luckily, Pulseview has a lot of functions to help us do this. The first is to set when Grandad presses the red button as zero, and the second is the ability to create markers at certain times.

![Pulseview with markers](../../assets/2026/CouchPotato/Markers.png)

From this, we get that Grandad stopped the carousel at 12.5 seconds and 54 seconds. [Wikipedia's Teletext article](https://en.wikipedia.org/wiki/Teletext#Data_transmission) states that Ceefax ran at 25 frames per second. I created a small Python program that would calculate which frames Grandad saw.

```python
t1 = 12.5
t2 = 54

fps = 25
roll = 24

print((t1*fps)%roll, (t2*fps)%roll)

```

This gives 0.5 and 6.0. Which go to screen 0 (as between 0 and 1 we are still on the 0th screen) and screen 6. Piecing these two frames together gives the flag.

## Flag

flag{vanilla...REDACTED...berries}