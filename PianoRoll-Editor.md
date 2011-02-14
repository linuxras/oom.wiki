[Home](https://github.com/ccherrett/oom/wiki)  [Getting Started](https://github.com/ccherrett/oom/wiki/GettingStarted)   [Arranger Window](https://github.com/ccherrett/oom/wiki/Arranger-window)   [Drum Editor](https://github.com/ccherrett/oom/wiki/Drum-Editor)  [Mixer Window](https://github.com/ccherrett/oom/wiki/Mixer-Window)  [TrackView](https://github.com/ccherrett/oom/wiki/TrackView)      [Tracks](https://github.com/ccherrett/oom/wiki/Tracks)   [Patch Sequencer](https://github.com/ccherrett/oom/wiki/Patch-Sequencer)  [Windows](https://github.com/ccherrett/oom/wiki/Windows)   [Instrument Sets](https://github.com/ccherrett/oom/wiki/Instrument-Sets)  [Shortcuts](https://github.com/ccherrett/oom/wiki/Shortcuts)   [Automation](https://github.com/ccherrett/oom/wiki/Automation)


[Creating a project](https://github.com/ccherrett/oom/wiki/Creating-a-project)
<br />
**OOM2 PianoRoll Editor**

If the Arranger Window is the panoramic view of your project, then the PianoRoll editor is the workshop. It's in the PianoRoll Editor where experienced midi users do much of their work, shaping and molding a midi performance with the primary tool of their trade.

The OOM2 PianoRoll editor (PR) is, using the same analogy, a complete toolset. Any midi data can be inputted, edited, or removed, in the PR. The OOM2 PR can hold several parts at a time, doing away with the need for multiple PR windows, one for each part.


[[https://github.com/ccherrett/oom/wiki/images/PR8.png]]

The PianoRoll window contains 5 essential sections.
<br />
**The Toolbar and Menu section**

<br />
[[https://github.com/ccherrett/oom/wiki/images/PR3.png|float]]


In The Toolbar and Menu region, there are the tools normally associated with functions like adding notes, removing them, splitting notes, glueing them, line draw tool, the solo button, display value boxes for timeline bar count and note name, which is directly linked to the position of the mouse pointer, and drop down boxes for snap and quantize values. 
As a more definite description:
<br />
[[https://github.com/ccherrett/oom/wiki/images/pointertool.png]]

**Pointer**  The pointer is your default to navigate and select with. 
<br />
[[https://github.com/ccherrett/oom/wiki/images/drawingtool.png]]

**Pencil** The pencil can be used to draw notes in the main canvas and draw events in the controller lanes. Hold the SHIFT key with the pencil, and draw any curve or shape you want. 
<br />
[[https://github.com/ccherrett/oom/wiki/images/erasertool.png]]

**Eraser** The Eraser tool removes events you click on.
<br />
[[https://github.com/ccherrett/oom/wiki/images/linetool.png]] 

**Linetool**   The line tool, used in the controller lanes, is used as a click once, click again tool to create smooth sets of events. After selecting the line tool, you click where you want the line to start, and then move the mouse to where you want the line to end, and click again. This draws a line across events, and modifies them accordingly.
<br />
[[https://github.com/ccherrett/oom/wiki/images/stepinput.png]]

**step input** This toggle button (CTRL + F8) turns step inputting on and off.
<br />
[[https://github.com/ccherrett/oom/wiki/images/audio.png]]

**Speaker** The speaker button turns on and off the ability to hear the currently active note.
<br />

<br />
The Transport icons:
<br />
[[https://github.com/ccherrett/oom/wiki/images/looptool.png]] 

**Loop** This is the loop function tool. Please be aware we've not tested this extensively, so your mileage may vary. (It's not at the top of our list)
<br />
[[https://github.com/ccherrett/oom/wiki/images/leftindicator.png]] 

**Left Indicator** This is the left indicator icon, used for positioning the left indicator in the ruler, and usually associated as one of a pair with the right indicator. Both indicators form a section within your project, that can define adding new parts, performing functions within a specified section, and importantly, are your indicators for punch in/out recording.
<br />
[[https://github.com/ccherrett/oom/wiki/images/rightindicator.png]] 

**Right Indicator** This is the natural partner of the Left Indicator.
<br />
[[https://github.com/ccherrett/oom/wiki/images/backtostart.png]] 

**Home** (Shortcut **Home** ) This function is to return the playback cursor to the start of your project.
<br />
[[https://github.com/ccherrett/oom/wiki/images/reverse.png]] 

**Reverse** (Shortcut **CTRL + Left Arrow**) This function moves the playback cursor back in the timeline, by grid, according the the snap value you have set.
<br />
[[https://github.com/ccherrett/oom/wiki/images/forwards.png]] 

**Forwards** (Shortcut **CTRL + Right Arrow**)  This function moves the playback cursor forward in the timeline, by grid, according the the snap value you have set.
<br />
[[https://github.com/ccherrett/oom/wiki/images/stop.png]] 

**Stop** (Shortcut **SPACE** as a toggle with the **play** function) This function stops playback.
<br />
[[https://github.com/ccherrett/oom/wiki/images/play.png]] 

**Play** (Shortcut **SPACE** as a toggle with the **stop** function)  This function starts playback.
<br />
[[https://github.com/ccherrett/oom/wiki/images/record.png]] 

**Record** (Shortcut toggle **R** on/off ) This function arms and dis-arms the global record state, and arms a selected track as well, if the track is not armed already. 

[[https://github.com/ccherrett/oom/wiki/images/solo.png]]
<br />
**Solo Button** As the name says, this is the solo button for the track you're working in. (shortcut is **S** , the same as the solo function in the main Arranger window)
<br />
[[https://github.com/ccherrett/oom/wiki/images/panic.png]] 

**Panic**  (Shortcut **P** ) This function is Midi Panic, and it sends an all notes off message globally, immediately stopping any midi events playing at the time. Highly useful for cutting off hanging midi notes, if the sampler or synth fails to responds to normal note off events, or the event was lost, for some reason.
<br />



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
<br />
<br />
*Work in progress....*
<br />
<br />
[Home](https://github.com/ccherrett/oom/wiki)  [Getting Started](https://github.com/ccherrett/oom/wiki/GettingStarted)   [Arranger Window](https://github.com/ccherrett/oom/wiki/Arranger-window)   [Drum Editor](https://github.com/ccherrett/oom/wiki/Drum-Editor)  [Mixer Window](https://github.com/ccherrett/oom/wiki/Mixer-Window)  [TrackView](https://github.com/ccherrett/oom/wiki/TrackView)      [Tracks](https://github.com/ccherrett/oom/wiki/Tracks)   [Patch Sequencer](https://github.com/ccherrett/oom/wiki/Patch-Sequencer)  [Patch Sequencer](https://github.com/ccherrett/oom/wiki/Patch-Sequencer)  [Instrument Sets](https://github.com/ccherrett/oom/wiki/Instrument-Sets)   [Shortcuts](https://github.com/ccherrett/oom/wiki/Shortcuts)   [Automation](https://github.com/ccherrett/oom/wiki/Automation)

[Creating a project](https://github.com/ccherrett/oom/wiki/Creating-a-project)