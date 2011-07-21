[Home](https://github.com/ccherrett/oom/wiki)  [QuickStart Manual](https://github.com/ccherrett/oom/wiki/Quick-Start-Manual)   [Installing OOM](https://github.com/ccherrett/oom/wiki/Installing-OOM)  [Getting Started](https://github.com/ccherrett/oom/wiki/Getting-Started)   [The Composer](https://github.com/ccherrett/oom/wiki/The-Composer)   Performer [Mixer Window](https://github.com/ccherrett/oom/wiki/Mixer-Window)  [TrackView](https://github.com/ccherrett/oom/wiki/TrackView)      [Tracks](https://github.com/ccherrett/oom/wiki/Tracks)   [Patch Sequencer](https://github.com/ccherrett/oom/wiki/Patch-Sequencer)  [Windows](https://github.com/ccherrett/oom/wiki/Windows)   [Instrument Sets](https://github.com/ccherrett/oom/wiki/Instrument-Sets)  [Shortcuts](https://github.com/ccherrett/oom/wiki/Shortcuts)   [Automation](https://github.com/ccherrett/oom/wiki/Automation)


[Creating a project](https://github.com/ccherrett/oom/wiki/Creating-a-project)
<br />
**The Performer**

If the Arranger Window is the panoramic view of your project, then the Performer is the workshop. It's in this pianoroll style canvas where dedicated midi users do much of their work, shaping and molding a midi performance with the primary tool of their trade.

The Performer (PR) is, using the same analogy, a complete toolset. Any midi data can be inputted, edited, or removed, in the PR. The PR can hold several parts at a time, doing away with the need for multiple PR windows, one for each part. For example, in the picture below you can see in the controller lane for volume, with some faint lines running across the drawn volume swell. These are the current volume settings for inactive parts you've loaded into the PR. They serve as a guide when you're editing controller data across multiple parts, and make it easy to "match" data you're inputting across those parts. 


[[https://github.com/ccherrett/oom/wiki/images/PR8.png]]

The Performer contains 5 essential sections.
<br />
**The Menu section**

<br />
[[https://github.com/ccherrett/oom/wiki/images/PR3.png]]
<br />
In the Menu region, there are the menus for PR related options and functions. On the right of this bar is a text box showing current patch loaded for the active part. When you have program change flags for the part, it will change accordingly.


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
[[https://github.com/ccherrett/oom/wiki/images/multiparttool.png|float]]

**Multipart** The multipart button shows or hides any ghosted parts or notes in the main canvas.
<br />
*The Transport icons:*
<br />
[[https://github.com/ccherrett/oom/wiki/images/PR9.png|float]] **Universal return** (Shortcut ** U ** ) This is the universal return tool. This function enables you to set a playback position with the cursor (PB), start playback, and when you press stop, the PB will return to the position you set automatically. A highly useful feature for tweaking and editing the same phrase until it's what you want. To turn it off, press CTRL + U, and the PB cursor will behave normally.
<br />
[[https://github.com/ccherrett/oom/wiki/images/looptool.png|float]] 

**Loop** This is the loop function tool. 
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



**The Orchestra Pit**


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
It's here in the Conductor tab of the Orchestra Pit that we notice a similarity with the main arranger window resource centre tab "Patch Sequencer". This section, and that tab, are linked, and any changes made in the Performer (PR) Patch Sequence will reflect in the Resource Centre tab. In the above picture, you can see there are a set of tabs already loaded with some checked, ready to use the Patch Sequencer. (You can find our more about the Patch Sequencer and how it works, in the Patch Sequencer page of this manual)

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

**The Performer canvas**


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
<br />
** Working in the Performer (PR) **
<br />
The PR will be familiar to experienced users as a matrix or pianoroll style editor. Notes are entered in the main canvas, and underneath that, the user can use and add controller lanes to edit CC data. The PR opens with the Volume, Velocity, and modulation CC lanes visible by default. To add additional lanes, press the ** CTRL ** icon at the bottom of the window, and a new lane will appear, which is Velocity by default. Press the ** S ** button in the header, and a list of possible CC lane types will appear. This list is initially populated with lane types you specified for the instrument set when you built the .idf file, but you can add any type you want from the sub menu. You can remove a lane at any time by pressing the ** X ** button.
<br />
<br />
On the left of the window, in the Orchestra Pit, is your bank and program change (patch) menu tab, called the **Conductor** . This is laid out in 2 panels vertically, which are firstly the group and patch lists you built in your .idf file in a tree format, and under that the patch sequencer. To add a patch to your patch sequencer (PS), simply select the required patch, and either doubleclick it, or press the ** I ** button. You can quickly build up sets of your favourite patches in the PS, as well as organising them in any order you like with the up and down arrows, or deleting them from the PS altogether. This system of bank and patch management has proved to be highly efficient here at the OpenOctaveProject, and puts your entire sample lib collection at your fingertips. Inputting many bank and patch changes across many tracks is a time consuming task, and our unique system, designed and built by the OpenOctaveProject team, seeks to reduce that workload as much as possible.

In the patch list above the PS, you can audition your patches first. We added this particularly for users of large sample libraries, who may be used to a familiar set of patches, and don't always remember the sound or effect of those patches they only use occasionally. Simply single click the patch and it will load, then try it out. Remember you will hear the last patch loaded, so if you want to go back to a patch, for comparison, as an example, you single click on it.

More about the Patch Sequencer, and it's powerful functions can be found on the Patch Sequencer page in this quick start manual.

<br />
** Step Inputting **
<br />
For any serious midi user's toolbox, Step Inputting is an essential addition. When confronted with a phrase you wish to write that is beyond effective or physical input from a midi keyboard when live recording, Step Inputting takes over, and enables you the chance to bring any phrase or complex set of notes to life. In OOM2 it's a simple process. Press the [[https://github.com/ccherrett/oom/wiki/images/stepinput.png]]     **Step Input**  toggle button (shortcut is **CTRL + F8** ) to enable it, and then set your grid size with the numerical keys, 1-7. When you enter a note, the playback cursor will advance to the end of the newly entered note, ready for the next entry. Simple. Using the grid size integers to determine the length of the note about to be inputted, the user can, with a little practise, enter notes at speed, and quickly build up a song, entirely within the PR, using step input note entry, live record right in the PR, and manipulation of CC data in the controller lanes to make that masterpiece sound more real.
<br />

**Adding program changes**
<br />
If there's a workflow function that can be done badly, or as an afterthought, it's adding program changes to a timeline. We put a great deal of thought into ours, and as a result, have a highly efficient system that takes much of the manual work out of adding, editing, and removing program changes, or as they are more commonly known, patches.

The process, like so much of OpenOctaveMidi's structure is simple, and user friendly, and this can be done with the mouse, or using qwerty shortcuts. In the case of simply adding a patch, using the mouse, select the patch in the PS, and then click in the timeline where you want the patch to be added. For shortcut users, click on the patch in the PS, then press ** \ ** (backslash). This will add the patch at the PB cursor.

Any patch that's added appears in the top strip of the timeline, as a flag.

(Picture of patch flags in the timeline)

Now we've added the patch, we may want to remove it. Click on it with the mouse, and press delete, and for shortcut users, position the PB cursor directly under the flag, and use the shortcut ** CTRL + \ **  . If you want to move the patch along the timeline, for example after you've moved the corresponding note, then select it with the mouse left button, and holding the button, drag it left or right. *Note: We are currently working to provide a shortcut set to carry out these functions, but they're not ready yet.*
<br />
A simply, efficient, and fast way of managing your program changes, as you edit, resulting in much less manual work.
<br />
<br />
**Multiple Parts in the Performer**
<br />
<br />
OOM, unlike many other programs, has a multi-part PR. Users can open multiple parts in one instance of the PR, compared to many commercial and opensource DAWs that require you to open a separate PianoRoll or matrix style instance for each part, or equivalent of a part.
We've taken this a big step further, and built tools that enable the user to work entirely in the PR, without referring to the Composer at all. The pianoroll interface has been around for quite some time now, and many users "read" pianoroll as easily, for example, as they read notation. We've concentrated on making it as easy as possible to work this way.

The PR has, in harmony with the powerful patch sequencer, an essential tool called the TrackList.
This feature is a list of your tracks, and parts, in an easy to see and use format, that enables you to build any profile of tracks and parts you want to work with in the PR, in any combination, at any time.
You can find the Tracklist in the PR Orchestra Pit, as a tab. 
The Tracklist contains every midi track you've added to your project, and if parts are already added to tracks, will list them as well.
At the bottom of the Tracklist is a checkbox called working view. Like the working view in the Composer, when checked, it only shows those tracks which have existing parts, so if you're working, for example, in 6 tracks, then when the Working View box is checked, you'll only see 6 tracks, and the parts listed for each track. Uncheck the box to view all your existing midi tracks.

To use the Tracklist is simple.

Check on and off the parts you want to see in the canvas. That's it. To bring any part to the top or active state, click on the part name on the Tracklist. The part will become active in the main canvas and the other parts will change colour, or more popularly recognised as identified in a "ghosted" state.

We've taken this further, and given you some important extra options.
You can add new parts directly in the PR for a track, at any point in the timeline, by positioning the PB (playback cursor) at the timeline point at which you wish to add a new part, then right clicking in the trackname, and choosing one of 2 options, **Add Part** , and **Add Part and Select** . **Add Part** will add a part to the track, but not appear straight away (you might want to add a part, for use later on). **Add Part and Select** will add the new part to the track, and show up immediately in the main canvas, ready for your input.

OOM is built with a strong emphasis on easy user choice colour coded identification for management of tracks, parts, etc. We've continued this philosophy in the track list. You can change a track or part colour at any time, by right clicking on a track name, or part name, and selecting a new colour from the menu. This is particularly useful for identifying particular parts that might be Verse, Chorus, "This part needs some extra work", and so on. 

Setting the Track colour means any new parts will use that colour.

Setting the part colour means the colour change affects that part.

With a lot of parts added to the main canvas, it could all too easily turn into a mess, and a lot of ghosted notes displayed at once tends to build fairly quickly into a grey "mass" over which you're trying to edit an active part. This is made a bit more complicated in a multi colour philosophy, so we solved this challenge by adding an alpha setting in the **note info** tab in the Orchestra Pit, giving you the choice of how much transparency you want for a particular colour scheme. This means that ghosted notes themselves have a variation in shade, and transparency, which effectively renders them individually readable, even in their ghosted state, and doesn't interfere with the active part.

At any time you can cycle through multiple parts, which will change in realtime by simply clicking either directly on parts, or left  clicking on a track name, and using the Up and Down arrows to navigate the list for both tracks and parts.

 
 
*Work in progress....*
<br />
<br />
[Home](https://github.com/ccherrett/oom/wiki)  [QuickStart Manual](https://github.com/ccherrett/oom/wiki/Quick-Start-Manual)   [Installing OOM](https://github.com/ccherrett/oom/wiki/Installing-OOM)  [Getting Started](https://github.com/ccherrett/oom/wiki/Getting-Started)   [The Composer](https://github.com/ccherrett/oom/wiki/The-Composer)   PianoRoll Editor  [Mixer Window](https://github.com/ccherrett/oom/wiki/Mixer-Window)  [TrackView](https://github.com/ccherrett/oom/wiki/TrackView)      [Tracks](https://github.com/ccherrett/oom/wiki/Tracks)   [Patch Sequencer](https://github.com/ccherrett/oom/wiki/Patch-Sequencer)  [Patch Sequencer](https://github.com/ccherrett/oom/wiki/Patch-Sequencer)  [Instrument Sets](https://github.com/ccherrett/oom/wiki/Instrument-Sets)   [Shortcuts](https://github.com/ccherrett/oom/wiki/Shortcuts)   [Automation](https://github.com/ccherrett/oom/wiki/Automation)

[Creating a project](https://github.com/ccherrett/oom/wiki/Creating-a-project)