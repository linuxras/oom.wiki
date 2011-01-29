[Home](https://github.com/ccherrett/oom/wiki)    [Getting Started](https://github.com/ccherrett/oom/wiki/GettingStarted)   [Arranger Window](https://github.com/ccherrett/oom/wiki/Arranger-window)  [Pianoroll Editor](https://github.com/ccherrett/oom/wiki/PianoRoll-Editor)  [Drum Editor](https://github.com/ccherrett/oom/wiki/Drum-Editor)  [Mixer Window](https://github.com/ccherrett/oom/wiki/Mixer-Window)    [TrackView](https://github.com/ccherrett/oom/wiki/TrackView)  [Patch Sequencer](https://github.com/ccherrett/oom/wiki/Patch-Sequencer)   [Windows](https://github.com/ccherrett/oom/wiki/Windows)    [Creating a project](https://github.com/ccherrett/oom/wiki/Creating-a-project)


**OOM2 Tracks**
<br  />
<br  />
The OOM2 design structure is by track type. The user can select a track type to perform a particular task,and this is not limited to just Midi or Wave, as "Buss" type tracks can be created right in the arranger window. All tracks in OOM2 are common, in they can be all be viewed not just in the Arranger Window but in the mixers as well, as mixer tracks, or Strips.

Midi and Audio, or Wave tracks have common functions, of Record (Red), Mute (Yellow), and Solo (Green). And they function in the same way. A track must be record-armed to hear anything. Multiple tracks can be record-armed, or muted, or soloed. In OOM2 we have a navigation function with a pair of shortcut actions, CTRL+ Up and Down arrows. When a track is record-armed, and in Global settings the option "Move single armed track with selection" is checked, the user can use these shortcuts to navigate quickly up and down the track list, with each highlighted track in turn record-armed, and unhighlighted tracks record dis-armed.

Tracks are colour coded for easy identification, so the user will quickly identify what type of track they're looking at. The colour is the same for the track's associated mixer strip, so retaining a continuity of visual recognition.


**Tracks**

<br  />
<br  />
<br  />
The track types are as follows:
<br  />
<br  />

**Midi Track Header**

[[https://github.com/ccherrett/oom/wiki/images/track-midi.png]]



A midi track contains common functions associated with using midi. In the track picture above:

**A** (button) is disabled in a midi track, as it relates to Audio automation.

**P** (toggle button) is the ports button.

The three pressable indicators are, in order:

**Record** (Red)

**Mute**   (Yellow)

**Solo**   (Green)

Track name. This is where you name your track. OOM2 is designed to allow you to make the names as long as you want. Simply slide the main canvas across, if you need more space.

A midi track will not transmit midi data if it not record-armed.
<br  />
<br  />
<br  />
<br  />
**Midi track mixer strip**


[[https://github.com/ccherrett/oom/wiki/images/mixer-midi.png|float]]
<br  />
<br  />
<br  />
<br  />

The Midi track associated mixer strip above has the following functions, reading from the top down:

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

**Audio**

[[https://github.com/ccherrett/oom/wiki/images/track-wave.png]]



An Audio track contains functions common with recording audio. In the track picture above:

**A** (toggle button) is track automation. Audio track automation can be be written while the track in a record state, by moving the mixer strip up and down in the Resource Centre Audio Track mixer strip. You can also use a mousewheel to perform the same function. When you press this key you will see a small popup that gives you the automation options for the track. You can choose any combination to make them visible over the track.


**P** (toggle button) This is the midi ports button and is disabled in Audio tracks.

The three pressable indicators are, in order:

**Record** (Red)

**Mute**   (Yellow)

**Solo**   (Green)

**Track name.** Choose the one you want, but remember track names in OOM2 are unique, and no 2 will be allowed to be the same.
<br  />
**Audio track mixer strip**


[[https://github.com/ccherrett/oom/wiki/images/mixer-wave.png|float]]
<br  />
The Audio track associated mixer strip has the following functions, reading from the top down:

**EffectsRack.** This section is where you load your plugins for the track. Press on the initial entry marked **Empty** and a menu will popup, with a list of options to choose from. Choose new, and you will get a further window that details the LADSPA plugins you currently have installed on your system. Choose one, and it will appear by name in the EffectsRack in the position you highlighted.

**NOTE.** *You must load a plugin with the same number of inputs and outputs you have for your track. If your track is mono, choose a plugin with 1 in and 1 out, if it's stereo, choose a plugin with 2 ins and 2 outs.*

The two buttons under the EffectsRack are:

**mono/stereo** (left button) This button changes your wave track from stereo to mono, or vice versa. The state of the track can be quickly identified by the number of circles on the button. (1 circle is mono, 2 is stereo)

**P** (right button) This is the pre and post fader button. *Note, we are aware of an issue with this function, and it's on our list of things to do*

**Aux** (rotary fader and value box) This function is present if there is an Aux send buss in your project. (and you add as many as you want) The Aux send performs an important function in that it captures the signal feed coming into the track (without cutting off the main audio signal going through the buss) and sends it to the Aux mixer strip. The user can add, for example, an effect plugin to the Aux mixer strip, and adjust the Aux value from the Audio Mixer strip, routing the aux signal through the effect. The most common example of this is using a reverb effect plugin in the Aux mixer strip. The user can "blend" the aux signal from the Audio track, with the Audio track main signal, and regulate the Wet (aux)/Dry (main) blend of signals.

**Slider and VU.** The main components in a mixer strip are the slider and VU meter. In OOM2, you can not only see the signal going up and down in the VU, but peak indicators too, to indicate the loudest value in your signal.

**Pan** (rotary fader, and value box) This is the pan control for the Wave mixer strip.

the six buttons at the bottom of the Audio track Mixer strip are as follows:

**Power** on/off (top left icon) This turns the mixer and track on and off. In the off state, the signal is disabled.

**Record** on/off (top right icon) Coupled with the record button in the Audio track header, and can be toggled on and off.

**Mute** on/off (middle left icon) Coupled with the mute button in the Audio track header, and can be toggled on and off.

**Solo** on/off (middle right icon) Coupled with the solo button in the Audio track header, and can be toggled on and off.

**Input ports** (bottom left icon) Pressing this button opens the input ports list, and enables you to select an input port for the track.

**Output ports** (bottom right icon) Pressing this button opens the output ports list, and enables you to select an output port for the track.

Underneath the 6 buttons is a small text area. This is your automation state. In the picture above it's set to off. Right click on the text and an option menu will appear with automation function options. These are Off, Write, Read, and Touch, representing the main Automation states. 
A little more explanation:

**Off.** Disables automation. No automation data written in the track will be read when playback is running.

**Write.** When this state is active, and the Wave track is record-armed, the user can start playback, and move the fader in the Wave strip up and down, writing automation values. Stop playback and the write state is dormant.

**Read.** When this state is active, and playback is commenced, the track will read and obey any automation values recorded.

**Touch.** When this state is active, the user can edit or adjust a previously written automation line. As for Write, record arm the track, and commence playback. when playback reaches the section you wish to edit, move the fader to the values you want.




**Effects Automation**

In addition to the default automation parameters in an Audio track, Volume and Pan, effect automation can be viewed, and edited, if a loaded plugin, or plugins, allows this. If, for example, you use a plugin that has 4 automatable values, when you press the automation button in the Audio track header, those values will appear as well.


<br  />
**Audio Input**

[[https://github.com/ccherrett/oom/wiki/images/track-input.png|float]]

An Input Buss/track is one half of your connections to the world outside OOM2. It's function is simple, to present external ports to OOM2 internal Wave tracks and Busses, and if required, OOM2 Outputs. 

In the Input Track header above are:

**A** (toggle button) track automation. Input track automation can be be written while the track in a record state, by moving the mixer strip up and down in the Resource Centre Audio Track mixer strip. You can also use a mousewheel to perform the same function. When you press this key you will see a small popup that gives you the automation options for the track. You can choose any combination to make them visible over the track.


**P** (toggle button) This is the midi ports button and is disabled in Input tracks.

The 2 pressable indicators in an Input track are, in order:

**Mute**   (Yellow)

**Solo**   (Green)

**Track name.** Choose the one you want, but remember track names in OOM2 are unique, and no 2 will be allowed to be the same.
<br  />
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

**Off.** Disables automation. No automation data written in the track will be read when playback is running.

**Write.** When this state is active, and the Input track is record-armed, the user can start playback, and move the fader in the Input mixer strip up and down, writing automation values. Stop playback and the write state is dormant.

**Read.** When this state is active, and playback is commenced, the track will read and obey any automation values recorded.

**Touch.** When this state is active, the user can edit or adjust a previously written automation line. As for Write, record-arm the track, and commence playback. when playback reaches the section you wish to edit, move the fader to the values you want.




**Effects Automation**

In addition to the default automation parameters in an Input track, Volume and Pan, effect automation can be viewed, and edited, if a loaded plugin, or plugins, allows this. If, for example, you use a plugin that has 4 automatable values, when you press the automation button in the Input track header, those values will appear as well.



<br  />

**Audio Output**

[[https://github.com/ccherrett/oom/wiki/images/track-output.png|float]]


An audio Output track/Buss is the other half of your connection with the world outside OOM2. It presents outputs externally, and in our use case at the OpenOctaveProject, does so using JACK client outputs. In the Output track picture above:

**A** (toggle button) is track automation. Output track automation can be be written while the track in a record state, by moving the mixer strip up and down in the Resource Centre Output Track mixer strip. You can also use a mousewheel to perform the same function. When you press this key you will see a small popup that gives you the automation options for the track. You can choose any combination to make them visible over the track.


**P** (toggle button) This is the midi ports button and is disabled in Output tracks.

The three pressable indicators are, in order:

**Record** (Red)

**Mute**   (Yellow)

**Solo**   (Green)

**Track name.** Choose the one you want, but remember track names in OOM2 are unique, and no 2 will be allowed to be the same.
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
**Aux**

[[https://github.com/ccherrett/oom/wiki/images/track-aux.png|float]]
The Aux track is a unique type of track that serves a single purpose, to accept signals from other tracks, and route them to an output. The Aux buss creates a single fader and value on all other Audio tracks and Busses, except Outputs, and each track that sends a signal to an Aux can be controlled with the Aux fader on its track, regulating how much signal the Aux gets. As the user adds another Aux, so another Aux value fader and value box appear. The user can add as many as he wants. (Common sense dictates 4 Aux sends would be sufficent for most projects, but there is no arbitrary limit built in.)

In the track view above:

**A** (toggle button) is track automation. Output track automation can be be written while the track in a record state, by moving the mixer strip up and down in the Resource Centre Output Track mixer strip. You can also use a mousewheel to perform the same function. When you press this key you will see a small popup that gives you the automation options for the track. You can choose any combination to make them visible over the track.


**P** (toggle button) This is the midi ports button and is disabled in Aux tracks.

The three pressable indicators are, in order:


**Mute**   (Yellow)

**Solo**   (Green)

**Track name.** Choose the one you want, but remember track names in OOM2 are unique, and no 2 will be allowed to be the same.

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
**Synth**

[[https://github.com/ccherrett/oom/wiki/images/track-synth.png|float]]

Synth tracks are also unique as they are created by adding a synth plugin instrument to the list, and when the user right clicks the synth track name, a menu pops up with the option "Show Gui". This opens the user interface for the synth, and enables direct control over sounds the synth will produce, along with the many features and presets found in some of those synths. When opening a synth track in OOM2, the user is presented with 2 types, M.E.S.S, and DSSI. The M.E.S.S synths live in OOM2, and are compiled as part of OOM2. DSSI synths are those you choose to install on your system. OOM2 will look for DSSI plugin synths on your system, and list them.

The synth track header shows the following functions:

**A** (toggle button) is track automation. Output track automation can be be written while the track in a record state, by moving the mixer strip up and down in the Resource Centre Output Track mixer strip. You can also use a mousewheel to perform the same function. When you press this key you will see a small popup that gives you the automation options for the track. You can choose any combination to make them visible over the track.


**P** (toggle button) This is the midi ports button and is used to choose the port for midi input for the synth.

The two pressable indicators are, in order:


**Mute**   (Yellow)

**Solo**   (Green)

**Track name.** Choose the one you want, but remember track names in OOM2 are unique, and no 2 will be allowed to be the same.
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
<br />
<br />
<br />
[Home](https://github.com/ccherrett/oom/wiki)    [Getting Started](https://github.com/ccherrett/oom/wiki/GettingStarted)   [Arranger Window](https://github.com/ccherrett/oom/wiki/Arranger-window)  [Pianoroll Editor](https://github.com/ccherrett/oom/wiki/PianoRoll-Editor)  [Drum Editor](https://github.com/ccherrett/oom/wiki/Drum-Editor)  [Mixer Window](https://github.com/ccherrett/oom/wiki/Mixer-Window)    [TrackView](https://github.com/ccherrett/oom/wiki/TrackView)  [Patch Sequencer](https://github.com/ccherrett/oom/wiki/Patch-Sequencer)   [Windows](https://github.com/ccherrett/oom/wiki/Windows)    [Creating a project](https://github.com/ccherrett/oom/wiki/Creating-a-project)





  