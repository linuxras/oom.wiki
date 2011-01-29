[Home](https://github.com/ccherrett/oom/wiki)  [Getting started](https://github.com/ccherrett/oom/wiki/GettingStarted) [Arranger Window](https://github.com/ccherrett/oom/wiki/Arranger-window) [Pianoroll Editor](https://github.com/ccherrett/oom/wiki/PianoRoll-Editor)  [Drum Editor](https://github.com/ccherrett/oom/wiki/Drum-Editor)  [TrackView](https://github.com/ccherrett/oom/wiki/TrackView)  [Tracks](https://github.com/ccherrett/oom/wiki/Tracks)   [Patch Sequencer](https://github.com/ccherrett/oom/wiki/Patch-Sequencer)   [Windows](https://github.com/ccherrett/oom/wiki/Windows) [Creating a project](https://github.com/ccherrett/oom/wiki/Creating-a-project)
<br />
**The Mixer Window**
<br />
<br />
<br />
The mixer is a detailed view of all the tracks and buss tracks in your project. The mixer can be more clearly defined by the user to show what he or she wishes, with an View menu in which the user can check on or off by track/buss type.
<br />
<br />
<br />
[[https://github.com/ccherrett/oom/wiki/images/mixer.png]]
<br />
<br />
**Midi track mixer strip**


[[https://github.com/ccherrett/oom/wiki/images/mixer-midi.png|float]]
<br />
<br />
<br />
The Midi mixer strip above has the following functions, reading from the top down:

**Var** (Variable. Assignable to any midi CC value you designate for any instrument set that responds to that CC command)

**Rev** (Reverb. For manipulating the Reverb of any midi instrument set that responds to this command)

**Cho** (Chorus. For manipulating the Chorus of any midi instrument set that responds to this command)
<br  />
<br  />
<br  />
<br  />
<br  />
**Slider and VU.** Midi VU events are calculated on the events that occur at points in the timeline. This is not a value driven VU display in the same sense as an Audio signal, but shows you the occurence of midi events. Useful for monitoring your midi playback, and input.
<br  />
<br  />
<br  />
<br  />
<br  />
**Pan.** This is midi pan, and will send a CC pan message to any device you're sending midi to.
<br  />


the six buttons at the bottom of the Midi Mixer strip are as follows:

**Power** on/off (top left icon) This turns the mixer and track on and off. In the off state, the data signal is disabled.

**Record** on/off (top right icon) Coupled with the record button in the midi track header, and can be toggled on and off.

**Mute** on/off (middle left icon) Coupled with the mute button in the midi track header, and can be toggled on and off.

**Solo** on/off (middle right icon) Coupled with the solo button in the midi track header, and can be toggled on and off.

**Input ports** (bottom left icon) Pressing this button opens the input ports list, and enables you to select an input port for the track.

**Output ports** (bottom right icon) Pressing this button opens the output ports list, and enables you to select an output port for the track.       

<br  />
<br  />
<br  />
<br  />
<br  />
<br  />
**Wave track mixer strip**


[[https://github.com/ccherrett/oom/wiki/images/mixer-wave.png|float]]
<br  />
The Wave track associated mixer strip has the following functions, reading from the top down:

**EffectsRack.** This section is where you load your plugins for the track. Press on the initial entry marked **Empty** and a menu will popup, with a list of options to choose from. Choose new, and you will get a further window that details the LADSPA plugins you currently have installed on your system. Choose one, and it will appear by name in the EffectsRack in the position you highlighted.

**NOTE.** *You must load a plugin with the same number of inputs and outputs you have for your track. If your track is mono, choose a plugin with 1 in and 1 out, if it's stereo, choose a plugin with 2 ins and 2 outs.*

The two buttons under the EffectsRack are:

**mono/stereo** (left button) This button changes your wave track from stereo to mono, or vice versa. The state of the track can be quickly identified by the number of circles on the button. (1 circle is mono, 2 is stereo)

**P** (right button) This is the pre and post fader button. *Note, we are aware of an issue with this function, and it's on our list of things to do*

**Aux** (rotary fader and value box) This function is present if there is an Aux send buss in your project. (and you add as many as you want) The Aux send performs an important function in that it captures the signal feed coming into the track (without cutting off the main audio signal going through the buss) and sends it to the Aux mixer strip. The user can add, for example, an effect plugin to the Aux mixer strip, and adjust the Aux value from the Wave Mixer strip, routing the aux signal through the effect. The most common example of this is using a reverb effect plugin in the Aux mixer strip. The user can "blend" the aux signal from the Wave track, with the Wave track main signal, and regulate the Wet (aux)/Dry (main) blend of signals.

**Slider and VU.** The main components in a mixer strip are the slider and VU meter. In OOM2, you can not only see the signal going up and down in the VU, but peak indicators too, to indicate the loudest value in your signal.

**Pan** (rotary fader, and value box) This is the pan control for the Wave mixer strip.

the six buttons at the bottom of the Wave track Mixer strip are as follows:

**Power** on/off (top left icon) This turns the mixer and track on and off. In the off state, the signal is disabled.

**Record** on/off (top right icon) Coupled with the record button in the Wave track header, and can be toggled on and off.

**Mute** on/off (middle left icon) Coupled with the mute button in the Wave track header, and can be toggled on and off.

**Solo** on/off (middle right icon) Coupled with the solo button in the Wave track header, and can be toggled on and off.

**Input ports** (bottom left icon) Pressing this button opens the input ports list, and enables you to select an input port for the track.

**Output ports** (bottom right icon) Pressing this button opens the output ports list, and enables you to select an output port for the track.


Underneath the 6 buttons is a small text area. This is your automation state. In the picture above it's set to off. Right click on the text and an option menu will appear with automation function options. These are Off, Write, Read, and Touch, representing the main Automation states. 
A little more explanation:

**Off.** Disables automation. No automation data written in the track will be read when playback is running.

**Write.** When this state is active, and the Wave track is record-armed, the user can start playback, and move the fader in the Wave strip up and down, writing automation values. Stop playback and the write state is dormant.

**Read.** When this state is active, and playback is commenced, the track will read and obey any automation values recorded.

**Touch.** When this state is active, the user can edit or adjust a previously written automation line. As for Write, record arm the track, and commence playback. when playback reaches the section you wish to edit, move the fader to the values you want.




**Effects Automation**

In addition to the default automation parameters in a Wave track, Volume and Pan, effect automation can be viewed, and edited, if a loaded plugin, or plugins, allows this. If, for example, you use a plugin that has 4 automatable values, when you press the automation button in the Wave track header, those values will appear as well.
<br />
<br />
<br />
<br />
<br />
<br />
<br />
**Input track mixer strip**


[[https://github.com/ccherrett/oom/wiki/images/mixer-input.png|float]]
<br  />
The Input track associated mixer strip has the following functions, reading from the top down:

**EffectsRack.** This section is where you load your plugins for the track. Press on the initial entry marked **Empty** and a menu will popup, with a list of options to choose from. Choose new, and you will get a further window that details the LADSPA plugins you currently have installed on your system. Choose one, and it will appear by name in the EffectsRack in the position you highlighted.

**NOTE.** *You must load a plugin with the same number of inputs and outputs you have for your track. If your track is mono, choose a plugin with 1 in and 1 out, if it's stereo, choose a plugin with 2 ins and 2 outs.*

The two buttons under the EffectsRack are:

**mono/stereo** (left button) This button changes your Input track from stereo to mono, or vice versa. The state of the track can be quickly identified by the number of circles on the button. (1 circle is mono, 2 is stereo)

**P** (right button) This is the pre and post fader button. *Note, we are aware of an issue with this function, and it's on our list of things to do*

**Aux** (rotary fader and value box) This function is present if there is an Aux send buss in your project. (and you add as many as you want) The Aux send performs an important function in that it captures the signal feed coming into the track (without cutting off the main audio signal going through the buss) and sends it to the Aux mixer strip. The user can add, for example, an effect plugin to the Aux mixer strip, and adjust the Aux value from the Input Mixer strip, routing the aux signal through the effect. The most common example of this is using a reverb effect plugin in the Aux mixer strip. The user can "blend" the aux signal from the Input mixer strip, with the Input buss main signal, and regulate the Wet (aux)/Dry (main) blend of signals.

**Slider and VU.** The main components in a mixer strip are the slider and VU meter. In OOM2, you can not only see the signal going up and down in the VU, but peak indicators too, to indicate the loudest value in your signal.

**Pan** (rotary fader, and value box) This is the pan control for the Input mixer strip.

the five buttons at the bottom of the Input track Mixer strip are as follows:

**Power** on/off (top left icon) This turns the mixer and track on and off. In the off state, the signal is disabled.

**Mute** on/off (middle left icon) Coupled with the mute button in the Input track header, and can be toggled on and off.

**Solo** on/off (middle right icon) Coupled with the solo button in the Input track header, and can be toggled on and off.

**Input ports** (bottom left icon) Pressing this button opens the input ports list, and enables you to select an external port as an input port for the track.

**Output ports** (bottom right icon) Pressing this button opens the output ports list, and enables you to select an output port for the track.

Underneath the five buttons is a small text area. This is your automation state. In the picture above it's set to off. Right click on the text and an option menu will appear with automation function options. These are Off, Write, Read, and Touch, representing the main Automation states. 
A little more explanation:
<br />
**Off.** Disables automation. No automation data written in the track will be read when playback is running.

**Write.** When this state is active, and the Input track is record-armed, the user can start playback, and move the fader in the Input mixer strip up and down, writing automation values. Stop playback and the write state is dormant.

**Read.** When this state is active, and playback is commenced, the track will read and obey any automation values recorded.

**Touch.** When this state is active, the user can edit or adjust a previously written automation line. As for Write, record-arm the track, and commence playback. when playback reaches the section you wish to edit, move the fader to the values you want.




**Effects Automation**

In addition to the default automation parameters in an Input track, Volume and Pan, effect automation can be viewed, and edited, if a loaded plugin, or plugins, allows this. If, for example, you use a plugin that has 4 automatable values, when you press the automation button in the Input track header, those values will appear as well.



<br  />
**Output track mixer strip**


[[https://github.com/ccherrett/oom/wiki/images/mixer-output.png|float]]



The Output track associated mixer strip has the following functions, reading from the top down:

**EffectsRack.** This section is where you load your plugins for the track. Press on the initial entry marked **Empty** and a menu will popup, with a list of options to choose from. Choose new, and you will get a further window that details the LADSPA plugins you currently have installed on your system. Choose one, and it will appear by name in the EffectsRack in the position you highlighted.

**NOTE.** *You must load a plugin with the same number of inputs and outputs you have for your track. If your track is mono, choose a plugin with 1 in and 1 out, if it's stereo, choose a plugin with 2 ins and 2 outs.*

The two buttons under the EffectsRack are:

**mono/stereo** (left button) This button changes your Output track from stereo to mono, or vice versa. The state of the track can be quickly identified by the number of circles on the button. (1 circle is mono, 2 is stereo)

**P** (right button) This is the pre and post fader button. *Note, we are aware of an issue with this function, and it's on our list of things to do.*


**Slider and VU.** The main components in a mixer strip are the slider and VU meter. In OOM2, you can not only see the signal going up and down in the VU, but peak indicators too, to indicate the loudest value in your signal.

**Pan** (rotary fader, and value box) This is the pan control for the Output mixer strip.

the six buttons at the bottom of the Output track mixer strip are as follows:

**Power** on/off (top left icon) This turns the mixer and track on and off. In the off state, the signal is disabled.

**Record** on/off (top right icon) Coupled with the record button in the Output track header, and can be toggled on and off.

**Mute** on/off (middle left icon) Coupled with the mute button in the Output track header, and can be toggled on and off.

**Solo** on/off (middle right icon) Coupled with the solo button in the Output track header, and can be toggled on and off.

**Input ports** (bottom left icon) Pressing this button opens the input ports list, and enables you to select an input port for the track.

**Output ports** (bottom right icon) Pressing this button opens the output ports list, and enables you to select an output port for the track.

Underneath the 6 buttons is a small text area. This is your automation state. In the picture above it's set to off. Right click on the text and an option menu will appear with automation function options. These are Off, Write, Read, and Touch, representing the main Automation states. 
A little more explanation:

**Off.** Disables automation. No automation data written in the track will be read when playback is running.

**Write.** When this state is active, and the Output track is record-armed, the user can start playback, and move the fader in the Wave strip up and down, writing automation values. Stop playback and the write state is dormant.

**Read.** When this state is active, and playback is commenced, the track will read and obey any automation values recorded.

**Touch.** When this state is active, the user can edit or adjust a previously written automation line. As for Write, record arm the track, and commence playback. when playback reaches the section you wish to edit, move the fader to the values you want.




**Effects Automation**

In addition to the default automation parameters in an Output track, Volume and Pan, effect automation can be viewed, and edited, if a loaded plugin, or plugins, allows this. If, for example, you use a plugin that has 4 automatable values, when you press the automation button in the Output track header, those values will appear as well.


<br  />
**Aux track mixer strip**


[[https://github.com/ccherrett/oom/wiki/images/mixer-aux.png|float]]
<br  />


**EffectsRack.** This section is where you load your plugins for the track. Press on the initial entry marked **Empty** and a menu will popup, with a list of options to choose from. Choose new, and you will get a further window that details the LADSPA plugins you currently have installed on your system. Choose one, and it will appear by name in the EffectsRack in the position you highlighted.

**NOTE.** *You must load a plugin with the same number of inputs and outputs you have for your track. If your track is mono, choose a plugin with 1 in and 1 out, if it's stereo, choose a plugin with 2 ins and 2 outs.*

The two buttons under the EffectsRack are:

**mono/stereo** (left button) This button changes your Aux track from stereo to mono, or vice versa. The state of the track can be quickly identified by the number of circles on the button. (1 circle is mono, 2 is stereo)

**P** (right button) This is the pre and post fader button. *Note, we are aware of an issue with this function, and it's on our list of things to do.*


**Slider and VU.** The main components in a mixer strip are the slider and VU meter. In OOM2, you can not only see the signal going up and down in the VU, but peak indicators too, to indicate the loudest value in your signal.

**Pan** (rotary fader, and value box) This is the pan control for the Aux mixer strip.

the four buttons at the bottom of the Aux track mixer strip are as follows:

**Power** on/off (top left icon) This turns the mixer and track on and off. In the off state, the signal is disabled.

**Mute** on/off (middle left icon) Coupled with the mute button in the Aux track header, and can be toggled on and off.

**Solo** on/off (middle right icon) Coupled with the solo button in the Aux track header, and can be toggled on and off.

**Output ports** (bottom right icon) Pressing this button opens the output ports list, and enables you to select an output port for the track.

Underneath the 4 buttons is a small text area. This is your automation state. In the picture above it's set to off. Right click on the text and an option menu will appear with automation function options. These are Off, Write, Read, and Touch, representing the main Automation states. 
A little more explanation:

**Off.** Disables automation. No automation data written in the track will be read when playback is running.

**Write.** When this state is active, and the Output track is record-armed, the user can start playback, and move the fader in the Wave strip up and down, writing automation values. Stop playback and the write state is dormant.

**Read.** When this state is active, and playback is commenced, the track will read and obey any automation values recorded.

**Touch.** When this state is active, the user can edit or adjust a previously written automation line. As for Write, record arm the track, and commence playback. when playback reaches the section you wish to edit, move the fader to the values you want.




**Effects Automation**

In addition to the default automation parameters in an Output track, Volume and Pan, effect automation can be viewed, and edited, if a loaded plugin, or plugins, allows this. If, for example, you use a plugin that has 4 automatable values, when you press the automation button in the Output track header, those values will appear as well.

<br  />
**Synth track mixer strip**


[[https://github.com/ccherrett/oom/wiki/images/mixer-synth.png|float]]


**EffectsRack.** This section is where you load your plugins for the track. Press on the initial entry marked **Empty** and a menu will popup, with a list of options to choose from. Choose new, and you will get a further window that details the LADSPA plugins you currently have installed on your system. Choose one, and it will appear by name in the EffectsRack in the position you highlighted.

**NOTE.** *You must load a plugin with the same number of inputs and outputs you have for your track. If your track is mono, choose a plugin with 1 in and 1 out, if it's stereo, choose a plugin with 2 ins and 2 outs.*

The two buttons under the EffectsRack are:

**mono/stereo** (left button) This button changes your Synth track from stereo to mono, or vice versa. The state of the track can be quickly identified by the number of circles on the button. (1 circle is mono, 2 is stereo) *Note that some synths are mono by design, and only one strip will appear.*

**P** (right button) This is the pre and post fader button. *Note, we are aware of an issue with this function, and it's on our list of things to do*

**Aux** (rotary fader and value box) This function is present if there is an Aux send buss in your project. (and you add as many as you want) The Aux send performs an important function in that it captures the signal feed coming into the track (without cutting off the main audio signal going through the buss) and sends it to the Aux mixer strip. The user can add, for example, an effect plugin to the Aux mixer strip, and adjust the Aux value from the Synth Mixer strip, routing the aux signal through the effect. The most common example of this is using a reverb effect plugin in the Aux mixer strip. The user can "blend" the aux signal from the Synth mixer strip, with the Synth buss main signal, and regulate the Wet (aux)/Dry (main) blend of signals.

**Slider and VU.** The main components in a mixer strip are the slider and VU meter. In OOM2, you can not only see the signal going up and down in the VU, but peak indicators too, to indicate the loudest value in your signal.

**Pan** (rotary fader, and value box) This is the pan control for the Synth mixer strip.

the five buttons at the bottom of the Synth track Mixer strip are as follows:

**Power** on/off (top left icon) This turns the mixer and track on and off. In the off state, the signal is disabled.

**Mute** on/off (middle left icon) Coupled with the mute button in the Synth track header, and can be toggled on and off.

**Solo** on/off (middle right icon) Coupled with the solo button in the Synth track header, and can be toggled on and off.

**Input ports** (bottom left icon) Pressing this button opens the input ports list, and enables you to select an external port as an input port for the track.

**Output ports** (bottom right icon) Pressing this button opens the output ports list, and enables you to select an output port for the track.

Underneath the five buttons is a small text area. This is your automation state. In the picture above it's set to off. Right click on the text and an option menu will appear with automation function options. These are Off, Write, Read, and Touch, representing the main Automation states. 
A little more explanation:

**Off.** Disables automation. No automation data written in the track will be read when playback is running.

**Write.** When this state is active, and the Synth track is record-armed, the user can start playback, and move the fader in the Synth mixer strip up and down, writing automation values. Stop playback and the write state is dormant.

**Read.** When this state is active, and playback is commenced, the track will read and obey any automation values recorded.

**Touch.** When this state is active, the user can edit or adjust a previously written automation line. As for Write, record-arm the track, and commence playback. when playback reaches the section you wish to edit, move the fader to the values you want.




**Effects Automation**

In addition to the default automation parameters in an Synth track, Volume and Pan, effect automation can be viewed, and edited, if a loaded plugin, or plugins, allows this. If, for example, you use a plugin that has 4 automatable values, when you press the automation button in the Input track header, those values will appear as well.
<br />
<br />
[Home](https://github.com/ccherrett/oom/wiki)  [Getting started](https://github.com/ccherrett/oom/wiki/GettingStarted) [Arranger Window](https://github.com/ccherrett/oom/wiki/Arranger-window) [Pianoroll Editor](https://github.com/ccherrett/oom/wiki/PianoRoll-Editor)  [Drum Editor](https://github.com/ccherrett/oom/wiki/Drum-Editor)  [TrackView](https://github.com/ccherrett/oom/wiki/TrackView)  [Tracks](https://github.com/ccherrett/oom/wiki/Tracks)  [Windows](https://github.com/ccherrett/oom/wiki/Windows)   [Patch Sequencer](https://github.com/ccherrett/oom/wiki/Patch-Sequencer)  [Creating a project](https://github.com/ccherrett/oom/wiki/Creating-a-project)






























