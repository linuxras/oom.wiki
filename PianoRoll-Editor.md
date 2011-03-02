[Home](https://github.com/ccherrett/oom/wiki)  [QuickStart Manual](https://github.com/ccherrett/oom/wiki/Quick-Start-Manual)  [Getting Started](https://github.com/ccherrett/oom/wiki/GettingStarted)   [Arranger Window](https://github.com/ccherrett/oom/wiki/Arranger-window)   [Drum Editor](https://github.com/ccherrett/oom/wiki/Drum-Editor)  [Mixer Window](https://github.com/ccherrett/oom/wiki/Mixer-Window)  [TrackView](https://github.com/ccherrett/oom/wiki/TrackView)      [Tracks](https://github.com/ccherrett/oom/wiki/Tracks)   [Patch Sequencer](https://github.com/ccherrett/oom/wiki/Patch-Sequencer)  [Windows](https://github.com/ccherrett/oom/wiki/Windows)   [Instrument Sets](https://github.com/ccherrett/oom/wiki/Instrument-Sets)  [Shortcuts](https://github.com/ccherrett/oom/wiki/Shortcuts)   [Automation](https://github.com/ccherrett/oom/wiki/Automation)


[Creating a project](https://github.com/ccherrett/oom/wiki/Creating-a-project)
<br />
**OOM2 PianoRoll Editor**

If the Arranger Window is the panoramic view of your project, then the PianoRoll editor is the workshop. It's in the PianoRoll Editor where experienced midi users do much of their work, shaping and molding a midi performance with the primary tool of their trade.

The OOM2 PianoRoll editor (PR) is, using the same analogy, a complete toolset. Any midi data can be inputted, edited, or removed, in the PR. The OOM2 PR can hold several parts at a time, doing away with the need for multiple PR windows, one for each part.


[[https://github.com/ccherrett/oom/wiki/images/PR8.png]]

The PianoRoll window contains 5 essential sections.
<br />
**The Menu section**

<br />
[[https://github.com/ccherrett/oom/wiki/images/PR3.png]]
<br />
In the Menu region, there are the menus for Pianoroll related options and functions.


<br />
**The Transport section**

[[https://github.com/ccherrett/oom/wiki/images/PR7.png]]


The transport section contains all the essentials for managing transport state, the midi panic button, and values for the part, or active note you're working with.
<br />
<br />

*The Tool icons:*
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
*The Transport icons:*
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
<br />
[[https://github.com/ccherrett/oom/wiki/images/solo.png]]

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



<br />
<br />
**Some useful commands**
<br />
There are some shortcuts in the PR that will help speed up your workflow, and enhance your midi editing experience. Here's a few:
<br />
**U** This shortcut enables you the chance to start the playback cursor from the same spot in the timeline, when toggled on. It's particularly useful when you want to play over the same section, tweaking as you go, and hearing the result. Simply position the PB cursor where you want play to start, then press **U**. Each time you press stop, the PB cursor will return to the same point. When you're ready to move on, simply press **U** again, and move the PB to a new location, repeating the process again, if desired.
<br />
**RETURN** The return key performs a specific task in the PR, and that is move the focus from the patch sequencer to the main canvas. When you have selected a patch in the PS, then press **RETURN**, the focus moves to the main canvas, and you can then insert program changes at the PB cursor location, with the **/** key. To remove a program change flag, locate the PB cursor directly under the flag, and press ** CTRL + \ **.
<br />
<br />
**Zoom and Scroll** The zoom and scroll features in the PR are excellent, and easy to use with few shortcuts to learn. In summary:
<br />
* Vertical Zoom --  **CTRL + SHIFT + PgUp/Pgdown** .

* Horizontal zoom -- **CTRL + PgUp/PgDown** .

* Scroll canvas up and down -- **SHIFT + PgUp/PgDown** .

* Scroll canvas horizontally -- **H/L**  (left/right).  
<br />
<br />
** Working in the PianoRoll **
<br />
The PianoRoll (PR) will be familiar to experienced users as a matrix style editor. Notes are entered in the main canvas, and underneath that, the user can use and add controller lanes to edit CC data. By default, the PR opens with the Volume and Velocity CC lanes visible by default. To add additional lanes, press the ** CTRL ** button at the bottom of the window, and a new lane will appear, which is Velocity by default. Press the ** S ** button in the header, and a list of possible CC lane types will appear. This list is initially populated with lane types you specified for the instrument set when you built the .idf file, but you can add any type you want from the sub menu. You can remove a lane at any time by pressing the ** X ** button.
<br />
<br />
On the left of the window is your bank and program change (patch) management system. This is laid out in 2 windows, which are the group and patch lists you built in your .idf file in a tree format, and under that is the patch sequencer. To add a patch to your patch sequencer (PS), simply select the required patch, and either doubleclick it, or press the ** I ** button. You can quickly build up sets of your favourite patches in the PS, as well as organising them in any order you like with the up and down arrows, or deleting them from the PS altogether. This system of bank and patch management has proved to be highly efficient here at the OpenOctaveProject, and puts your entire sample lib collection at your fingertips. Inputting many bank and patch changes across many tracks is a time consuming task, and our unique system, designed and built by the OpenOctaveProject team, seeks to reduce that workload as much as possible.
<br />
** Step Inputting **
<br />
For any serious midi user's toolbox, Step Inputting is an essential addition. When confronted with a phrase you wish to write that is beyond effective or physical input from a midi keyboard when live recording, Step Inputting takes over, and enables you the chance to bring any phrase or complex set of notes to life. In OOM2 it's a simple process. Press the [[https://github.com/ccherrett/oom/wiki/images/stepinput.png]] ** Step Input **  toggle button (shortcut is ** CTRL + F8 ** ) to enable it, and then set your grid size with the numerical keys, 1-7. When you enter a note, the playback cursor will advance to the end of the newly entered note, ready for the next entry. Simple. Using the grid size integers to determine the length of the note about to be inputted, the user can, with a little practise, enter notes at speed, and quickly build up a song, entirely within the PR, using both step input note entry, and manipulation of CC data in the controller lanes to make that masterpiece sound more real.
<br />
**Multiple parts in the PR **
<br />
Step inputting shows it's real strength when coupled with multiple parts loaded in the PR, and this is a big part of what makes the OOM2 PR so powerful. The process, like so much of OOM2's design is user friendly, and simple. In the arranger window, select the parts you want to use at the same time in the PR. When all are highlighted, open the PR, and using ALT + Left/Right arrows, you can quickly switch between selected parts. Whichever part you have currently selected is coloured, but the other parts are still visible in the "background" as greyed notes, if you've entered any. You can check at any time which part you're in, by looking at the window header.
The part you have selected will sound correctly, according to which instrument you've defined for the track in which the part is created. Should you wish to continue step inputting notes beyond the end of the current part length, switch to the arranger window, and drag the part with the pencil tool to increase the length.
<br />
*User's tip.  When building your song, it's worth having a quick think about how you wish to record your midi data. If Step inputting is the bulk of your intended input process, then add empty parts in the arranger for the expected length of the song (as a start point) for each track you wish to step input into. This will save you time later on dragging parts in the arranger, as that masterpiece takes shape. If you live midi record into tracks where you've added full song length parts, the live record will merge with the existing part, and you can then edit that input in the same part you're working in, in the PR, so there's no need to add extra tracks, or glue parts together.* 
<br />
*Work in progress....*
<br />
<br />
[Home](https://github.com/ccherrett/oom/wiki)  [QuickStart Manual](https://github.com/ccherrett/oom/wiki/Quick-Start-Manual)  [Getting Started](https://github.com/ccherrett/oom/wiki/GettingStarted)   [Arranger Window](https://github.com/ccherrett/oom/wiki/Arranger-window)   [Drum Editor](https://github.com/ccherrett/oom/wiki/Drum-Editor)  [Mixer Window](https://github.com/ccherrett/oom/wiki/Mixer-Window)  [TrackView](https://github.com/ccherrett/oom/wiki/TrackView)      [Tracks](https://github.com/ccherrett/oom/wiki/Tracks)   [Patch Sequencer](https://github.com/ccherrett/oom/wiki/Patch-Sequencer)  [Patch Sequencer](https://github.com/ccherrett/oom/wiki/Patch-Sequencer)  [Instrument Sets](https://github.com/ccherrett/oom/wiki/Instrument-Sets)   [Shortcuts](https://github.com/ccherrett/oom/wiki/Shortcuts)   [Automation](https://github.com/ccherrett/oom/wiki/Automation)

[Creating a project](https://github.com/ccherrett/oom/wiki/Creating-a-project)