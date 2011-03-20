[Home](https://github.com/ccherrett/oom/wiki)  [QuickStart Manual](https://github.com/ccherrett/oom/wiki/Quick-Start-Manual)  [Getting Started](https://github.com/ccherrett/oom/wiki/GettingStarted) [Arranger Window](https://github.com/ccherrett/oom/wiki/Arranger-window)    [Pianoroll Editor](https://github.com/ccherrett/oom/wiki/PianoRoll-Editor)  [Drum Editor](https://github.com/ccherrett/oom/wiki/Drum-Editor)  [Mixer Window](https://github.com/ccherrett/oom/wiki/Mixer-Window)  [TrackView](https://github.com/ccherrett/oom/wiki/TrackView)  [Tracks](https://github.com/ccherrett/oom/wiki/Tracks)  [Windows](https://github.com/ccherrett/oom/wiki/Windows) [Instrument Sets](https://github.com/ccherrett/oom/wiki/Instrument-Sets)   [Shortcuts](https://github.com/ccherrett/oom/wiki/Shortcuts)   [Automation](https://github.com/ccherrett/oom/wiki/Automation)


[Creating a project](https://github.com/ccherrett/oom/wiki/Creating-a-project) 
<br />
**Patch Sequencer**

The OOM2 Patch Sequencer was designed and built by the OpenOctave team. It performs a very important function as part of the overall workflow, and that is the management and automation of bank and patch program changes. For experienced Midi writers and users, the handling of extremely large and complex sample libraries is always an important consideration in workflow. For an orchestral writer, who might insert several hundred, or thousands, of program changes in a project, often with repetitive sequences, i.e. Up and Down bows for strings, the workflow process is often extremely time consuming. The Patch Sequencer is built to take as much of the "donkey work" out of program change data input as possible.

**So how does it work?**
<br />

[[https://github.com/ccherrett/oom/wiki/images/Pseq1.png|float]]         
     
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
<br />
<br />
<br />

The Patch Sequencer components:




[[https://github.com/ccherrett/oom/wiki/images/pseqtrackname.png|float]]


This is the name of the track you're working in.

<br />
<br />
<br />
<br />
<br />
                        
[[https://github.com/ccherrett/oom/wiki/images/pseqpatchbutton.png|float]]

This is the patch button. You press this to open the group and patch selection for this track's loaded instrument set, and choose the patch you want to add to the patch list.


<br />
<br />
<br />
<br />
<br />             
           
[[https://github.com/ccherrett/oom/wiki/images/pseqpatchlist1.png|float]]

<br />
This is the heart of the Patch Sequencer, where you have listed all the patches you want to load for your current project.

<br />
The picture shows a set of patches loaded, but none checked (no tick in the checkbox next to the patch name). 
The user can use the Patch Sequencer in this state as if he were inputting single patch changes. The highlighted patch is the active patch and will be inserted in the ruler bar of the PianoRoll Editor when the user performs the action "insert program change" with the qwerty key "\". This is done at the playback cursor (PB), so it's important to position it on the timeline where you want to insert the change, before you press the key. Don't worry if you make a mistake however, as "CTRL +\" removes the programe change inserted, again only at the position of the PB.
In this state, any highlighted patch can be inserted at the PB, with the \, and the user will do this pretty quickly as his chosen patches are all in view, and he can simply highlight which one he wants to insert next.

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

[[https://github.com/ccherrett/oom/wiki/images/pseqeditbuttons.png|float]]



This set of buttons are used to move the highlighted patch up and down in the list (the arrow buttons, clone a highlighted patch and add it to the list (the clone button), and the delete patch button (trash button)




<br />
[[https://github.com/ccherrett/oom/wiki/images/Pseq2.png|float]]




In this picture the user has checked 2 patches, with the intent of inserting a "sequence" of program changes in his project, in the order the patches are checked. And that's important enough to repeat. 

**The patch sequencer works in the order the patches are checked.** 



If you're editing a long phrase of notes where the patch changes you're inserting are in a particular order, then check them in that order. Don't forget, you can change the order of patches in the list, so if you feel you'd be more confident by putting a sequence of patches one after the other, to remember the order of the sequence, then do so.
Highlight the first checked patch in your sequence, then position the PB, and press "\". The first patch will be entered at the PB, and the highlight in the PC jumps to the next patch in your sequence. In our example, there are 2 staccato patches checked, so the sequencer will alternate between the 2 for as long as the patches are checked and you keep pressing "\".
This is particularly useful for extended phrases, where the string section is alternating bows up and down for quite some time. The patch sequencer is part of a focus trio of panels, being the main canvas, patch list, and patch sequencer. The user can rotate between these panels with the **CTRL + ENTER** shortcut, and patches can be inserted directly in the ruler, even when the patch sequencer has the focus. The PB cursor and insert patch commands work from this panel. Using the up and down arrows to navigate the patches loaded in the PS, the user can quickly insert patches in the timeline, either part of a sequence as described above, or individually, for whichever patch is highlighted.

Remember:

**The sequencer always works from the highlighted note.**



If the user gets to a note where he wants to insert a single change then go back to the sequence, he can highlight an unchecked patch, insert it at the PB, then move the highlight back his sequence, choosing the patch he wants to insert first. A good example of this is sample libaries with non-release (NR) and release (R) samples. For a series of notes the user inserts NR program changes, using the sequencer, Up,Down,Up,Down, and so on. When he reached the note he wants to use a R sample for, he highlights the non-checked patch, then inserts it into the timeline at the PB. He can then go back to his sequence, or uncheck the patches in that sequence, and quickly build up a new sequence.

The Patch Sequencer is a powerful tool for the user, that with practise, will considerably reduce midi editing time, and let the user get on with more individual editing tasks.

We hope you enjoy using it.
<br />
<br />
<br />
<br />
<br />
<br />
[Home](https://github.com/ccherrett/oom/wiki)  [QuickStart Manual](https://github.com/ccherrett/oom/wiki/Quick-Start-Manual)  [Getting Started](https://github.com/ccherrett/oom/wiki/GettingStarted) [Arranger Window](https://github.com/ccherrett/oom/wiki/Arranger-window)    [Pianoroll Editor](https://github.com/ccherrett/oom/wiki/PianoRoll-Editor)  [Drum Editor](https://github.com/ccherrett/oom/wiki/Drum-Editor)  [Mixer Window](https://github.com/ccherrett/oom/wiki/Mixer-Window)  [TrackView](https://github.com/ccherrett/oom/wiki/TrackView)  [Tracks](https://github.com/ccherrett/oom/wiki/Tracks)  [Tracks](https://github.com/ccherrett/oom/wiki/Tracks)  [Instrument Sets](https://github.com/ccherrett/oom/wiki/Instrument-Sets)  [Shortcuts](https://github.com/ccherrett/oom/wiki/Shortcuts)   [Automation](https://github.com/ccherrett/oom/wiki/Automation)


[Creating a project](https://github.com/ccherrett/oom/wiki/Creating-a-project) 








