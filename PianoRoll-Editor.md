[Home](https://github.com/ccherrett/oom/wiki)  [Getting Started](https://github.com/ccherrett/oom/wiki/GettingStarted)   [Arranger Window](https://github.com/ccherrett/oom/wiki/Arranger-window)   [Drum Editor](https://github.com/ccherrett/oom/wiki/Drum-Editor)  [Mixer Window](https://github.com/ccherrett/oom/wiki/Mixer-Window)  [TrackView](https://github.com/ccherrett/oom/wiki/TrackView)      [Tracks](https://github.com/ccherrett/oom/wiki/Tracks)   [Patch Sequencer](https://github.com/ccherrett/oom/wiki/Patch-Sequencer)  [Windows](https://github.com/ccherrett/oom/wiki/Windows)   [Instrument Sets](https://github.com/ccherrett/oom/wiki/Instrument-Sets)  


[Creating a project](https://github.com/ccherrett/oom/wiki/Creating-a-project)
<br />
**OOM2 PianoRoll Editor**

If the Arranger Window is the panoramic view of your project, then the PianoRoll editor is the workshop. It's in the PianoRoll Editor where experienced midi users do much of their work, shaping and molding a midi performance with the primary tool of their trade.

The OOM2 PianoRoll editor (PR) is, using the same analogy, a complete toolset. Any midi data can be inputted, edited, or removed, in the PR. The OOM2 PR can hold several parts at a time, doing away with the need for multiple PR windows, one for each part.


[[https://github.com/ccherrett/oom/wiki/images/PR2.png]]

The PianoRoll window contains 5 essential sections.

**The Toolbar and Menu section**

<br />
[[https://github.com/ccherrett/oom/wiki/images/PR3.png|float]]


In The Toolbar and Menu region, there are the tools normally associated with functions like adding notes, removing them, splitting notes, glueing them, line draw tool, the solo button, display value boxes for timeline bar count and note name, which is directly linked to the position of the mouse pointer, and drop down boxes for snap and quantize values. 
As a more definite description, going from right to left:

**step input** This toggle button (CTRL + F8) turn step inputting on and off.

**Speaker** The speaker button turns on and off the ability to hear the currently active note.

**Edit tools**  Pointer, Pencil, Eraser, and Linedraw. The pointer is your default to navigate and select with. The pencil can be used to draw notes in the main canvas and draw events in the controller lanes. Hold the SHIFT key with the pencil, and draw any curve or shape you want. The Eraser tool removes events you click on. The line tool, used in the controller lanes, is used as a click once, click again tool to create smooth sets of events. After selecting the line tool, you click where you want the line to start, and then move the mouse to where you want the line to end, and click again.

**Solo Button** As the name says, this is the solo button for the track you're working in. (shortcut is S, the same as the solo function in the main Arranger window)




**The track parameters section**


[[https://github.com/ccherrett/oom/wiki/images/PR4.png|float]]
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
It's here in the Track Parameters region that we notice a similarity with the main arranger window resource centre tab "Patch Sequencer". This section, and that tab, are linked, and any changes made in the PR Patch Sequence will reflect in the Resource Centre tab. In the above picture, you can see there are a set of tabs already loaded with some checked, ready to use the Patch Sequencer. (You can find our more about the Patch Sequencer and how it works, in the Patch Sequencer page of this manual)

<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />

**The PR canvas**


[[https://github.com/ccherrett/oom/wiki/images/PR5.png]]


The PR canvas is your canvas, ready for your creative input. It's here that notes are entered,edited, and removed, program changes are entered (in the ruler bar)and removed, and is a direct picture of where you are in the timeline.


**The controller lanes**


[[https://github.com/ccherrett/oom/wiki/images/PR6.png]]


The controller lanes are your window to expression. In the controller lanes, with the pencil tool (shortcut is D) you can draw curves, lines, edit events of all types and any function that is CC editable. By default, the PR opens with Volume and Velocity lanes open, but with the **CTRL** button at the bottom of the controller lane section, you can popup a menu to add more lanes. Each lane has an S and a X in its header. S opens the menu to change the CC type, and X closes the lane.


**The Transport section**

[[https://github.com/ccherrett/oom/wiki/images/PR7.png]]


The transport section contains all the essentials for managing transport state, the midi panic button, and values for the part, or active note you're working with.
<br />
**Workflow Shortcuts**

We're designing the PR with one aim in mind. To carry out the 3 DAW essentials, input,edit, and remove, with as few actions as possible. It's a common standard that a robust shortcut set aids the workflow more than any other means of doing so. Long time users of DAWs will know that there are long term potential health issues with using a mouse for every single task, and that using the mouse for large scale work is much slower.

In the OOM2 PR, nearly every action can be carried out with a qwerty, at speed.
Here's a list of the default shortcuts, and their explained action, currently available in the PR. We plan to add more  and further tune and refine these in the near future.


**CTRL + SPACE** Move PB (playback cursor) to active note. *This action is designed to keep you moving forward, by having the PB in close proximity to the phrase you're working on. A typical use case is: You've recorded a phrase of notes live, that is you've played them in, recording them while playback is running. The PB has stopped a little way past the phrase. You open the PR with **CTRL + E**, and you have the notes in front of you, with the PB out of view. Tap the **RIGHT or LEFT arrrow keys**, and one note will turn yellow. This is your active note. Now hit the **CTRL + SPACE** shortcut, and the PB will appear next to the active note.
This action is also useful when you want to record some midi notes live, but step input a few more in the same phrase. Open the PR, and press **CTRL + F8** to toggle on step input, and you can start entering notes with your midi keyboard.

**CTRL + A** Select all. This is the standard select all function for most operating systems.

**CTRL + SHIFT + A** Select none. The natural partner of **CTRL + A**

**CTRL + I** Invert Selection. This action will reverse a group of notes in order.

**ALT + Y** Select events/parts inside locators. This action will highlight all notes inside the locators. You can perform group edit functions on these notes, like raising or lowering velocities with the **UP arrow** and **Down arrow** keys.

**ALT + U** Select events/parts outside locators. This action will highlight all notes outside locators. Useful for editing groups of notes, but leaving those inside the locators untouched.

**ALT + LEFT arrow** Select previous part. OOM2's PR can open multiple parts in one window. This action enables you to cycle backwards, highlighting each part in turn, for editing.

**ALT + RIGHT arrow** Select  next part. This action is the natural partner of **ALT + LEFT arrow** and enables you to cycle forwards, highlighting each part in turn.

**LEFT** Select nearest part/event to the left. This is a quick navigation action to make notes active in turn going backwards, or left on your screen.

**RIGHT** Select nearest part/event to the right. This is a quick navigation action, and the natural partner of **LEFT**, to make notes active in turn going forwards, or right.

**SHIFT + LEFT arrow** Add nearest part/event on the left to selection. This action adds the next note to the left to the currently active note.

**SHIFT + RIGHT arrow** Add nearest part/event on the right to selection. This action adds the next note to the right to the currently active note.

**CTRL + UP arrow** Increase pitch. This action moves the currently active note up by 1 semitone in pitch at a time.

**CTRL + DOWN arrow** Decrease pitch. This action moves the currently active note down by 1 semitone in pitch at a time.

**CTRL + RIGHT arrow** Increase event position. This action moves the active note to the right by the currently selected grid designation.

**CTRL + LEFT arrow** Decrease event position. This action moves the active note to the left by the currently selected grid designation.

**ALT + P** Set locators to selection. This action move the indicators to either side of the active note, or set of active notes.

**INSERT (ins)** Insert at location. This action insert an event at the current position of the PB.

**CTRL + SHIFT + RIGHT** Increase length. This action increases the length of the note by the currently selected grid value.

**CTRL + SHIFT + LEFT** Decrease length. This action decreases the length of the note by the currently selected grid value.

**CTRL + PgUp** Zoom in. 

**CTRL + PgUp** Zoom out.

**CTRL + J** Go to current position.

**H** Scroll left. This action scrolls the view left.

**L** Scroll right. This action scrolls the view right.

**ALT + L** Set fixed length on midi notes. This action sets a pre-determined length on selected midi notes.

**SHIFT + E** Over Quantize.

**SHIFT + R** Note on quantize.

**SHIFT + T** Note on/off quantize.

**CTRL + ALT + Q** Configure quantize.

**0** Set quantize/snap to Off.

**1** Set quantize/snap to 1/1

**2** Set quantize/snap to 1/2

**3** Set quantize/snap to 1/4

**4** Set quantize/snap to 1/8

**5** Set quantize/snap to 1/16

**6** Set quantize/snap to 1/32

**7** Set quantize/snap to 1/64

**T** Toggle triplet quantization.

**.** Toggle punctuation quantization.

**,** Toggle punctuation quantization. (2)

**CTRL + F8** Toggle step input. This action toggles step input, and enables the insertion of notes with a midi keyboard at the PB.

**UP arrow** Increase velocity for selection. This action enables you to increase the velocity of the active note, or active notes, in real time

**DOWN arrow** Decrease velocity for selection.This action enables you to decrease the velocity of the active note, or active notes, in real time

** \ ** Insert program change. This action enables you to insert a program change at the PB cursor. Simply position the PB cursor at the required point in the ruler, and press ** \ ** , and the PC will appear as a small green flag in the uppermost bar of the ruler.

** CTRL + \ ** Delete program change. This action is the natural partner of **\**, and will delete a PC at the PB cursor position.

**I** Select Instrument. This shortcut is used in the patch sequencer to open the drop down list of all the patches for the instrument set in that track.

**A** Pointer. This tool shortcut changes the mouse cursor to a pointer.

**D** Pencil. This tool shortcut changes the mouse cursor to a pencil.

**B** Eraser. This tool shortcut changes the mouse cursor to an eraser.

**F** Line. This tool shortcut changes the mouse cursor to a line tool.


As we refine the workflow further, the default shortcuts may change, but as users, you can define your own anyway. Simply double click the entry in the shortcuts manager, and press define, then enter the shortcut you want. press apply, and it will be update to reflect your change.
<br />
<br />
*Work in progress....*
<br />
<br />
[Home](https://github.com/ccherrett/oom/wiki)  [Getting Started](https://github.com/ccherrett/oom/wiki/GettingStarted)   [Arranger Window](https://github.com/ccherrett/oom/wiki/Arranger-window)   [Drum Editor](https://github.com/ccherrett/oom/wiki/Drum-Editor)  [Mixer Window](https://github.com/ccherrett/oom/wiki/Mixer-Window)  [TrackView](https://github.com/ccherrett/oom/wiki/TrackView)      [Tracks](https://github.com/ccherrett/oom/wiki/Tracks)   [Patch Sequencer](https://github.com/ccherrett/oom/wiki/Patch-Sequencer)  [Patch Sequencer](https://github.com/ccherrett/oom/wiki/Patch-Sequencer)  [Instrument Sets](https://github.com/ccherrett/oom/wiki/Instrument-Sets)   

[Creating a project](https://github.com/ccherrett/oom/wiki/Creating-a-project)