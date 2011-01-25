**Patch Sequencer**

The OOM2 Patch Sequencer was designed and built by the OpenOctave team. It performs a very important function as part of the overall workflow, and that is the management and automation of bank and patch program changes. For experienced Midi writers and users, the handling of extremely large and complex sample libraries is always an important consideration in workflow. For an orchestral writer, who might insert several hundred, or thousands, of program changes in a project, often with repetitive sequences, i.e. Up and Down bows for strings, the workflow process is often extremely time consuming. The Patch Sequencer is built to take as much of the "donkey work" out of program change data input as possible.

So how does it work?

![Patch Sequencer](https://github.com/ccherrett/oom/wiki/images/Pseq1.png)

This picture is the Patch Sequencer (also known as the PS) with a set of patches loaded, but none selected. 
The user can use the Sequencer in this state as if he were inputting single patch changes. The highlighted patch is the active patch and will be inserted in the ruler bar of the PianoRoll Editor when the user performs the action "insert program change" with the qwerty key "\". This is done at the playback cursor, so it's important to position it on the timeline where you want to insert the change, before you press the key. Don't worry if you make a mistake however, as "CTRL +\" removes the programe change inserted, again at the position of the PB.




![Patch Sequencer](https://github.com/ccherrett/oom/wiki/images/Pseq1.png)


