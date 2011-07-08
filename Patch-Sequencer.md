[Home](https://github.com/ccherrett/oom/wiki)  [QuickStart Manual](https://github.com/ccherrett/oom/wiki/Quick-Start-Manual)  [Installing OOM](https://github.com/ccherrett/oom/wiki/Installing-OOM)   [Getting Started](https://github.com/ccherrett/oom/wiki/GettingStarted) [The Composer](https://github.com/ccherrett/oom/wiki/The-Composer)    [Pianoroll Editor](https://github.com/ccherrett/oom/wiki/PianoRoll-Editor)  [Mixer Window](https://github.com/ccherrett/oom/wiki/Mixer-Window)  [TrackView](https://github.com/ccherrett/oom/wiki/TrackView)  [Tracks](https://github.com/ccherrett/oom/wiki/Tracks)  Patch Sequencer [Windows](https://github.com/ccherrett/oom/wiki/Windows) [Instrument Sets](https://github.com/ccherrett/oom/wiki/Instrument-Sets)   [Shortcuts](https://github.com/ccherrett/oom/wiki/Shortcuts)   [Automation](https://github.com/ccherrett/oom/wiki/Automation)


[Creating a project](https://github.com/ccherrett/oom/wiki/Creating-a-project) 
<br />
**Patch Sequencer**

The OOM2 Patch Sequencer was designed and built by the OpenOctave team. It performs a very important function as part of the overall workflow, and that is the management and automation of bank and patch program changes. For experienced Midi writers and users, the handling of extremely large and complex sample libraries is always an important consideration in workflow. For an orchestral writer, who might insert several hundred, or thousands, of program changes in a project, often with repetitive sequences, i.e. Up and Down bows for strings, the workflow process is often extremely time consuming. The Patch Sequencer is built to take as much of the "donkey work" out of program change data input as possible.

**So how does it work?**
<br />

[[https://github.com/ccherrett/oom/wiki/images/Pseq4.png|float]] **Patch List ** 

This is the patch list, detailing all the patches you have for the instruments set you loaded for the track. To add a patch from this list, to the patch sequencer, simply select or highlight a patch and either double click on it, or press the shortcut ** I ** . In addition to adding patches to the PS, the user can single click on an entry in the patch list, and that patch will be loaded, so the user can audition his patches before deciding which one to add to the PS. 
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

[[https://github.com/ccherrett/oom/wiki/images/pseqeditbuttons.png|float]]



This set of buttons are used to move the highlighted patch up and down in the list (the arrow buttons, clone a highlighted patch and add it to the list (the clone button), and the delete patch button (trash button)




<br />
[[https://github.com/ccherrett/oom/wiki/images/Pseq5.png|float]]

In this picture the user has checked 2 patches, with the intent of inserting a "sequence" of program changes in his project, in the order the patches are checked. And that's important enough to repeat. 

**The patch sequencer works in the order the patches are checked.** 


If you're editing a long phrase of notes where the patch changes you're inserting are in a particular order, then check them in that order. Don't forget, you can change the order of patches in the list, so if you feel you'd be more confident by putting a sequence of patches one after the other, to remember the order of the sequence, then do so.
Highlight the first checked patch in your sequence, then position the PB, and press ** \ ** . The first patch will be entered at the PB, and the highlight in the PC jumps to the next patch in your sequence. In our example, there are 2 staccato patches checked, so the sequencer will alternate between the 2 for as long as the patches are checked and you keep pressing ** \ ** .
This is particularly useful for extended phrases, where the string section is alternating bows up and down for quite some time. 

The patch sequencer is part of a focus trio of panels, being the main canvas, patch list, and patch sequencer. The user can rotate between these panels with the **CTRL + ENTER** shortcut, and patches can be inserted directly in the ruler, when either the patch sequencer or main canvas has the focus. Using the up and down arrows to navigate the patches loaded in the PS, the user can quickly insert patches in the timeline, either part of a sequence as described above, or individually, for whichever patch is highlighted. This is particularly useful when inserting patches in a phrase or long part that requires many patch changes.

Remember:

**The sequencer always works from the highlighted note.**


If the user gets to a note where he wants to insert a single change then go back to the sequence, he can highlight an unchecked patch, insert it at the PB, then move the highlight back his sequence, choosing the patch he wants to insert first. A good example of this is sample libaries with non-release (NR) and release (R) samples. For a series of notes the user inserts NR program changes, using the sequencer, Up,Down,Up,Down, and so on. When he reached the note he wants to use a R sample for, he highlights the non-checked patch, then inserts it into the timeline at the PB. He can then go back to his sequence, or uncheck the patches in that sequence, and quickly build up a new sequence.


The shortcuts for this feature are:

** \ ** insert a patch in the timeline at the PB cursor

**CTRL + \ ** remove an existing patch at the PB cursor

** CTRL + ENTER ** rotate the focus between the main PR canvas, the patch list, and the patch sequencer

** I ** inserts a patch from the patch list into the patch sequencer
<br />

The Patch Sequencer is a powerful tool for the user, that with practise, will considerably reduce midi editing time, and let the user get on with more individual editing tasks.

We hope you enjoy using it.
<br />
<br />
<br />

[Home](https://github.com/ccherrett/oom/wiki)  [QuickStart Manual](https://github.com/ccherrett/oom/wiki/Quick-Start-Manual)  [Installing OOM](https://github.com/ccherrett/oom/wiki/Installing-OOM)   [Getting Started](https://github.com/ccherrett/oom/wiki/GettingStarted) [The Composer](https://github.com/ccherrett/oom/wiki/The-Composer)    [Pianoroll Editor](https://github.com/ccherrett/oom/wiki/PianoRoll-Editor)  [Mixer Window](https://github.com/ccherrett/oom/wiki/Mixer-Window)  [TrackView](https://github.com/ccherrett/oom/wiki/TrackView)  [Tracks](https://github.com/ccherrett/oom/wiki/Tracks)  [Tracks](https://github.com/ccherrett/oom/wiki/Tracks)  Patch Sequencer  [Instrument Sets](https://github.com/ccherrett/oom/wiki/Instrument-Sets)  [Shortcuts](https://github.com/ccherrett/oom/wiki/Shortcuts)   [Automation](https://github.com/ccherrett/oom/wiki/Automation)


[Creating a project](https://github.com/ccherrett/oom/wiki/Creating-a-project) 








