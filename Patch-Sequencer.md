**Patch Sequencer**

The OOM2 Patch Sequencer was designed and built by the OpenOctave team. It performs a very important function as part of the overall workflow, and that is the management and automation of bank and patch program changes. For experienced Midi writers and users, the handling of extremely large and complex sample libraries is always an important consideration in workflow. For an orchestral writer, who might insert several hundred, or thousands, of program changes in a project, often with repetitive sequences, i.e. Up and Down bows for strings, the workflow process is often extremely time consuming. The Patch Sequencer is built to take as much of the "donkey work" out of program change data input as possible.

So how does it work?

![Patch Sequencer](https://github.com/ccherrett/oom/wiki/images/Pseq1.png)

In the picture above, we see, from the top, the track name, the bank and patch set for the instrument set loaded in this track, denoted here as the button "Select Patch", a list window in which a set of patches are loaded, then at the bottom of the list, 2 arrows which when pressed move the highlighted patch up and down in the order, a button with musical notes on, which when pressed clone a patch and add it to the list, and a trash button, which deletes a patch from the list.

The picture shows a set of patches loaded, but none checked (no tick in the checkbox next to the patch name). 
The user can use the Patch Sequencer in this state as if he were inputting single patch changes. The highlighted patch is the active patch and will be inserted in the ruler bar of the PianoRoll Editor when the user performs the action "insert program change" with the qwerty key "\". This is done at the playback cursor (PB), so it's important to position it on the timeline where you want to insert the change, before you press the key. Don't worry if you make a mistake however, as "CTRL +\" removes the programe change inserted, again only at the position of the PB.
In this state, any highlighted patch can be inserted at the PB, with the \, and the user will do this pretty quickly as his chosen patches are all in view, and he can simply highlight which one he wants to insert next.




![Patch Sequencer](https://github.com/ccherrett/oom/wiki/images/Pseq2.png)

In the picture above the user has checked some patches, with the intent of inserting a "sequence" of program changes in his project, in the order the patches are checked. And that's important enough to repeat. *The patch sequence works in the order the patches are checked.* If you're editing a long phrase of notes where the patch changes you're inserting are in a particular order, then check them in that order. Don't forget, you can change the order of patches in the list, so if you feel you'd be more confident by putting a sequence of patches one after the other, to remember the order of the sequence, then do so.
Highlight the first checked patch in your sequence, then position the PB, and press "\". The first patch will be entered at the PB, and the highlight in the PC jumps to the next patch in your sequence. In our example, there are 2 staccato patches checked, so the sequencer will alternate between the 2 for as long as the patches are checked and you keep pressing "\".
This is particularly useful for extended phrases, where the string section are alternating bow up and down for quite some time.

If the user gets to a note where he wants to insert a single change then go back to the sequence, he can highlight an unchecked note, insert it at the PB, then move the highlight back his sequence, choosing the patch he wants to insert first.
