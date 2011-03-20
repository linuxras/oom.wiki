[Home](https://github.com/ccherrett/oom/wiki)  [QuickStart Manual](https://github.com/ccherrett/oom/wiki/Quick-Start-Manual)  [Getting Started](https://github.com/ccherrett/oom/wiki/GettingStarted)   [Arranger Window](https://github.com/ccherrett/oom/wiki/Arranger-window)   [Drum Editor](https://github.com/ccherrett/oom/wiki/Drum-Editor)  [Mixer Window](https://github.com/ccherrett/oom/wiki/Mixer-Window)  [TrackView](https://github.com/ccherrett/oom/wiki/TrackView)      [Tracks](https://github.com/ccherrett/oom/wiki/Tracks)   [Patch Sequencer](https://github.com/ccherrett/oom/wiki/Patch-Sequencer)  [Windows](https://github.com/ccherrett/oom/wiki/Windows)   [Instrument Sets](https://github.com/ccherrett/oom/wiki/Instrument-Sets)  [Shortcuts](https://github.com/ccherrett/oom/wiki/Shortcuts)   [Automation](https://github.com/ccherrett/oom/wiki/Automation)


[Creating a project](https://github.com/ccherrett/oom/wiki/Creating-a-project)
<br />
**OOM2 PianoRoll Editor**

If the Arranger Window is the panoramic view of your project, then the PianoRoll editor is the workshop. It's in the PianoRoll Editor where dedicated midi users do much of their work, shaping and molding a midi performance with the primary tool of their trade.

The OOM2 PianoRoll editor (PR) is, using the same analogy, a complete toolset. Any midi data can be inputted, edited, or removed, in the PR. The OOM2 PR can hold several parts at a time, doing away with the need for multiple PR windows, one for each part. For example, in the picture below you can see in the controller lane for volume, with some faint lines running across the drawn volume swell. These are the current volume settings for inactive parts you've loaded into the PR. They serve as a guide when you're editing controller data across multiple parts, and make it easy to "match" data you're inputting across those parts. 


[[https://github.com/ccherrett/oom/wiki/images/PR8.png]]

The PianoRoll window contains 5 essential sections.
<br />
**The Menu section**

<br />
[[https://github.com/ccherrett/oom/wiki/images/PR3.png]]
<br />
In the Menu region, there are the menus for Pianoroll related options and functions. On the right of this bar is a text box showing current patch loaded for the active part. When you have program change flags for the part, it will change accordingly.


<br />
**The Transport section**

[[https://github.com/ccherrett/oom/wiki/images/PR7.png]]


The transport section contains all the essentials for managing transport state, the midi panic button, and values for the part, or active note you're working with.
<br />
<br />

*The Tool icons:*
<br />
[[https://github.com/ccherrett/oom/wiki/images/pointertool.png|float]]

**Pointer**  The pointer is your default to navigate and select with. 
<br />
[[https://github.com/ccherrett/oom/wiki/images/drawingtool.png|float]]

**Pencil** The pencil can be used to draw notes in the main canvas and draw events in the controller lanes. Hold the SHIFT key with the pencil, and draw any curve or shape you want. 
<br />
[[https://github.com/ccherrett/oom/wiki/images/erasertool.png|float]]

**Eraser** The Eraser tool removes events you click on.
<br />
[[https://github.com/ccherrett/oom/wiki/images/linetool.png|float]] 

**Linetool**   The line tool, used in the controller lanes, is used as a click once, click again tool to create smooth sets of events. After selecting the line tool, you click where you want the line to start, and then move the mouse to where you want the line to end, and click again. This draws a line across events, and modifies them accordingly.
<br />
[[https://github.com/ccherrett/oom/wiki/images/stepinput.png|float]]

**step input** This toggle button (CTRL + F8) turns step inputting on and off.
<br />
[[https://github.com/ccherrett/oom/wiki/images/audio.png|float]]

**Speaker** The speaker button turns on and off the ability to hear the currently active note.
<br />

<br />
*The Transport icons:*
<br />
[[https://github.com/ccherrett/oom/wiki/images/PR9.png|float]] **Universal return** (Shortcut ** U ** ) This is the universal return tool. This function enables you to set a playback position with the cursor, start playback, and when you press stop, the PB will return to the position you set automatically. A highly useful feature for tweaking and editing the same phrase until it's what you want. To turn it off, press CTRL + U, and the PB cursor will behave normally.
<br />
[[https://github.com/ccherrett/oom/wiki/images/looptool.png|float]] 

**Loop** This is the loop function tool. Please be aware we've not tested this extensively, so your mileage may vary. (It's not at the top of our list)
<br />
[[https://github.com/ccherrett/oom/wiki/images/leftindicator.png|float]] 

**Left Indicator** This is the left indicator icon, used for positioning the left indicator in the ruler, and usually associated as one of a pair with the right indicator. Both indicators form a section within your project, that can define adding new parts, performing functions within a specified section, and importantly, are your indicators for punch in/out recording.
<br />
[[https://github.com/ccherrett/oom/wiki/images/rightindicator.png|float]] 

**Right Indicator** This is the natural partner of the Left Indicator.
<br />
[[https://github.com/ccherrett/oom/wiki/images/backtostart.png|float]] 

**Home** (Shortcut **Home** ) This function is to return the playback cursor to the start of your project.
<br />
[[https://github.com/ccherrett/oom/wiki/images/reverse.png|float]] 

**Reverse** (Shortcut **CTRL + Left Arrow**) This function moves the playback cursor back in the timeline, by grid, according the the snap value you have set.
<br />
[[https://github.com/ccherrett/oom/wiki/images/forwards.png|float]] 

**Forwards** (Shortcut **CTRL + Right Arrow**)  This function moves the playback cursor forward in the timeline, by grid, according the the snap value you have set.
<br />
[[https://github.com/ccherrett/oom/wiki/images/stop.png|float]] 

**Stop** (Shortcut **SPACE** as a toggle with the **play** function) This function stops playback.
<br />
[[https://github.com/ccherrett/oom/wiki/images/play.png|float]] 

**Play** (Shortcut **SPACE** as a toggle with the **stop** function)  This function starts playback.
<br />
[[https://github.com/ccherrett/oom/wiki/images/record.png|float]] 

**Record** (Shortcut toggle **R** on/off ) This function arms and dis-arms the global record state, and arms a selected track as well, if the track is not armed already. 
<br />
[[https://github.com/ccherrett/oom/wiki/images/solo.png|float]]

**Solo Button** As the name says, this is the solo button for the track you're working in. (shortcut is **S** , the same as the solo function in the main Arranger window)
<br />
[[https://github.com/ccherrett/oom/wiki/images/panic.png|float]] 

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

**The PR canvas**


[[https://github.com/ccherrett/oom/wiki/images/PR5.png]]


The PR canvas is your canvas, ready for your creative input. It's here that notes are entered,edited, and removed, program changes are entered (in the ruler bar)and removed, and is a direct picture of where you are in the timeline.


**The controller lanes**


[[https://github.com/ccherrett/oom/wiki/images/PR6.png]]


The controller lanes are your window to expression. In the controller lanes, with the pencil tool (shortcut is ** D ** ) you can draw curves, lines, edit events of all types and any function that is CC editable. By default, the PR opens with Volume and Velocity lanes open, but with the **CTRL** button at the bottom of the controller lane section, you can popup a menu to add more lanes. Each lane has an S and a X in its header. S opens the menu to change the CC type, and X closes the lane.



<br />
<br />
**Some useful commands**
<br />
There are some shortcuts in the PR that will help speed up your workflow, and enhance your midi editing experience. Here's a few:
<br />
[[https://github.com/ccherrett/oom/wiki/images/PR9.png|float]] **Universal return** (Shortcut is **U** )This shortcut gives you the opportunity to start the playback cursor from the same spot in the timeline, when turned on. It's particularly useful when you want to play over the same section, tweaking as you go, and hearing the result. Simply position the PB cursor where you want play to start, then press **U**. Each time you press stop, the PB cursor will return to the same point. When you're ready to move on and select a new universal position, simply press **U** again, and move the PB to a new location, repeating the process again, if desired. you can reset the position at any time, even during playback.

To turn the Universal Position function off, press **CTRL + U** .
<br />
**CTRL + RETURN** The ctrl + return action performs a specific task in the PR, and that is move the focus around what we consider to be the working trio of panels, being the patch list, patch sequencer, and main canvas. From inside either the patch sequencer, or main canvas, you can insert patches in the timeline where the PB cursor is located. It is more than reasonable to assume that when inserting patch changes in, for example, a song length part, you need never leave the patch sequencer when inserting patches in the timeline, for the entire length of the part. CTRL + return will enable you to rotate from panel to panel quickly, without using the mouse, if so desired. And this function proves highly useful when adding patches to the PS from the patch list. Add the patches you want, with the **I** key, then press ctrl + return to move the focus to the PS, and start adding patche to your masterpiece. Both the patch list, and the patch sequencer can be navigated with the up and down arrows. *Note that pressing left or right arrows moves the focus back to the main canvas automatically.*
<br />
<br />
**Zoom and Scroll** The zoom and scroll features in the PR are excellent, and easy to use with few shortcuts to learn. In summary:
<br />
Vertical Zoom --  **CTRL + SHIFT + PgUp/Pgdown** .

Horizontal zoom -- **CTRL + PgUp/PgDown** .

Scroll canvas up and down -- **SHIFT + PgUp/PgDown** .

Scroll canvas horizontally -- **H/L**  (left/right).  
<br />
Note movement navigation -- **ALT + left/right/up/down arrows**
<br />
** Working in the PianoRoll **
<br />
The PianoRoll (PR) will be familiar to experienced users as a matrix style editor. Notes are entered in the main canvas, and underneath that, the user can use and add controller lanes to edit CC data. The PR opens with the Volume and Velocity CC lanes visible by default. To add additional lanes, press the ** CTRL ** button at the bottom of the window, and a new lane will appear, which is Velocity by default. Press the ** S ** button in the header, and a list of possible CC lane types will appear. This list is initially populated with lane types you specified for the instrument set when you built the .idf file, but you can add any type you want from the sub menu. You can remove a lane at any time by pressing the ** X ** button.
<br />
<br />
On the left of the window is your bank and program change (patch) management system. This is laid out in 2 windows, which are the group and patch lists you built in your .idf file in a tree format, and under that is the patch sequencer. To add a patch to your patch sequencer (PS), simply select the required patch, and either doubleclick it, or press the ** I ** button. You can quickly build up sets of your favourite patches in the PS, as well as organising them in any order you like with the up and down arrows, or deleting them from the PS altogether. This system of bank and patch management has proved to be highly efficient here at the OpenOctaveProject, and puts your entire sample lib collection at your fingertips. Inputting many bank and patch changes across many tracks is a time consuming task, and our unique system, designed and built by the OpenOctaveProject team, seeks to reduce that workload as much as possible.

In the patch list above the PS, you can audition your patches first. We added this particularly for users of large sample libraries, who may be used to a familiar set of patches, and don't always remember the sound or effect of those patches they only use occasionally. Simply single click the patch and it will load, then try it out. Remember you will hear the last patch loaded, so if you want to go back to a patch, for comparison, as an example, you single click on it.

<br />
** Step Inputting **
<br />
For any serious midi user's toolbox, Step Inputting is an essential addition. When confronted with a phrase you wish to write that is beyond effective or physical input from a midi keyboard when live recording, Step Inputting takes over, and enables you the chance to bring any phrase or complex set of notes to life. In OOM2 it's a simple process. Press the [[https://github.com/ccherrett/oom/wiki/images/stepinput.png]] ** Step Input **  toggle button (shortcut is ** CTRL + F8 ** ) to enable it, and then set your grid size with the numerical keys, 1-7. When you enter a note, the playback cursor will advance to the end of the newly entered note, ready for the next entry. Simple. Using the grid size integers to determine the length of the note about to be inputted, the user can, with a little practise, enter notes at speed, and quickly build up a song, entirely within the PR, using step input note entry, live record right in the PR, and manipulation of CC data in the controller lanes to make that masterpiece sound more real.
<br />
**Multiple parts in the PR **
<br />
Step inputting shows it's real strength when coupled with multiple parts loaded in the PR, and this is a big part of what makes the OOM2 PR so powerful. The process, like so much of OOM2's design is user friendly, and simple. In the arranger window, select the parts you want to use at the same time in the PR. When all are highlighted, open the PR, and using ALT + Left/Right arrows, you can quickly switch between selected parts. Whichever part you have currently selected is coloured, but the other parts are still visible in the "background" as greyed notes, if you've entered any. You can check at any time which part you're in, by looking at the window header.
The part you have selected will sound correctly, according to which instrument you've defined for the track in which the part is created. Should you wish to continue step inputting notes beyond the end of the current part length, just keep going. OOM2 will extend the part as you write.
<br />
*User's tip.  When building your song, it's worth having a quick think about how you wish to record your midi data. In the PR, you can step input, or record live, and either method will extend the part to any length you want. Just keep writing/recording.*
<br />

**Adding program changes**
<br />
If there's a workflow function that can be done badly, or as an afterthought, it's adding program changes to a timeline. We put a great deal of thought into ours, and as a result, have a highly efficient system that takes much of the manual work out of adding, editing, and removing program changes, or as they are more commonly known, patches.

The process, like so much of OpenOctaveMidi's structure is simple, and user friendly, and this can be done with the mouse, or using qwerty shortcuts. In the case of simply adding a patch, using the mouse, select the patch in the PS, and then click in the timeline where you want the patch to be added. For shortcut users, click on the patch in the PS, then press ** \ ** (backslash). This will add the patch at the PB cursor.

 Now we've added the patch, we may want to remove it. Click on it with the mouse, and press delete, and for shortcut users, position the PB cursor directly under the flag, and use the shortcut **CTRL + \ **. If you want to move the patch along the timeline, for example after you've moved the corresponding note, then select it with the mouse left button, and holding the button, drag it left or right. Using shortcuts, you can highlight the patch flag with **ALT + S**, then move it left and right with **CTRL + ALT + greater/less** keys (period and comma). To unhighlight the current flag, and highlight a new one, position the PB cursor under the new one, and press **ALT + S ** . This will unhighlight the old flag, and highlight the new one. To move between flags, selecting each one in turn, either click on the next patch with the mouse, or using shortcuts, select each patch in turn using **CTRL + ALT + LEFT/RIGHT** .
<br />
A simply, efficient, and fast way of managing your program changes, as you edit, resulting in much less manual work.
<br />
*Work in progress....*
<br />
<br />
[Home](https://github.com/ccherrett/oom/wiki)  [QuickStart Manual](https://github.com/ccherrett/oom/wiki/Quick-Start-Manual)  [Getting Started](https://github.com/ccherrett/oom/wiki/GettingStarted)   [Arranger Window](https://github.com/ccherrett/oom/wiki/Arranger-window)   [Drum Editor](https://github.com/ccherrett/oom/wiki/Drum-Editor)  [Mixer Window](https://github.com/ccherrett/oom/wiki/Mixer-Window)  [TrackView](https://github.com/ccherrett/oom/wiki/TrackView)      [Tracks](https://github.com/ccherrett/oom/wiki/Tracks)   [Patch Sequencer](https://github.com/ccherrett/oom/wiki/Patch-Sequencer)  [Patch Sequencer](https://github.com/ccherrett/oom/wiki/Patch-Sequencer)  [Instrument Sets](https://github.com/ccherrett/oom/wiki/Instrument-Sets)   [Shortcuts](https://github.com/ccherrett/oom/wiki/Shortcuts)   [Automation](https://github.com/ccherrett/oom/wiki/Automation)

[Creating a project](https://github.com/ccherrett/oom/wiki/Creating-a-project)