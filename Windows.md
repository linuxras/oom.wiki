[Home](https://github.com/ccherrett/oom/wiki) [QuickStart Manual](https://github.com/ccherrett/oom/wiki/Quick-Start-Manual)  [Installing OOM](https://github.com/ccherrett/oom/wiki/Installing-OOM)   [Getting started](https://github.com/ccherrett/oom/wiki/GettingStarted)  [The Composer](https://github.com/ccherrett/oom/wiki/The-Composer) [Pianoroll Editor](https://github.com/ccherrett/oom/wiki/PianoRoll-Editor)  [Mixer Window](https://github.com/ccherrett/oom/wiki/Mixer-Window)  [TrackView](https://github.com/ccherrett/oom/wiki/TrackView)  [Tracks](https://github.com/ccherrett/oom/wiki/Tracks)   [Patch Sequencer](https://github.com/ccherrett/oom/wiki/Patch-Sequencer)   Windows [Instrument Sets](https://github.com/ccherrett/oom/wiki/Instrument-Sets)  [Shortcuts](https://github.com/ccherrett/oom/wiki/Shortcuts)   [Automation](https://github.com/ccherrett/oom/wiki/Automation)


[Creating a project](https://github.com/ccherrett/oom/wiki/Creating-a-project)
<br />
In this page, and in order to keep the intent of a quick start guide for our users, this page contains other popup or menu windows outside of the main windows. 
<br />
<br />
**Audio Connections Manager**
<br />
[[https://github.com/ccherrett/oom/wiki/images/connectionmanager1.png|float]]
<br />
The routing manager is your window for audio inputs and outputs. It's organised as follows:
<br />
**Track List** The track list is a complete list of all your ports, both internal, and external. As you highlight a particular item in the list, the other windows will only show you what you can connect to, or from, and the current connections for that item. In the bottom window, it shows you what's connected already. At any time, you can highlight the connection in the **current routes** window, and press **remove** to disconnect that connection.


**Inputs**  The window for inputs is, as it says, the possible inputs for the highlighted item in the track list. you can choose the input you want and press the **connect** button to make your connections, and the new connection appears in the bottom **current routes** window. At any time you can highlight that connection in the **current routes** window, and press **remove**.  


**Outputs** The window for outputs is the outputs available to the highlighted item in the track list. You can choose the output you want, press connect, and the new connection will appear in the **current routes** window. At any time you can highlight that connection in the **current routes** window, and press **remove**.


**Current Routes window** The current routes window shows the connections currently made in OOM2. At any time you can remove a connection you've made, by pressing **remove**.

In the routing manager you may see double entries for some items, these are inputs and outputs facing outwards, that is, they connect to external ports. The internal routing system intelligently determines whether you're using a mono or stereo track, and makes the connections, mono, or stereo, as a single track list item.
<br />
<br />
**Shortcuts Manager**
<br />
<br />
[[https://github.com/ccherrett/oom/wiki/images/shortcutswindow1.png]]

**Shortcuts Manager** The shortcuts manager displays by category, or all, the shortcut definitions in OOM2. You can change these to your own requirements, by double clicking on the listed item in the right hand window, and then press **Define**. A new popup will appear. Be aware we're going to increase this list regularly as part of redesigning a professional default key set for OOM2.
<br />
**Shortcut define window**
<br />
[[https://github.com/ccherrett/oom/wiki/images/shortcutpopup.png]]
<br />
Press the key or Modifier + Key you want, and click **OK**. If you change your mind, press **Cancel**.
<br />
<br />
**The Midi Ports Manager**
<br /> 
<br />
[[https://github.com/ccherrett/oom/wiki/images/midiport3.png]]
<br />
<br />
The Midi Routing Manager is your ports configuration component. It's here you set the parameters for midi ports, and they are as follows, from the left:
<br />
[[https://github.com/ccherrett/oom/wiki/images/midiport2.png]]
<br />
**Port Number** This is the number of your port. OOM2 currently has an arbitrary limit of 200 midi ports, but we are planning to remove this limit in the near future.


**GUI** Some midi devices or synths have a GUI function, it here that you will see a highlighted button to signify if this is the case.


**I** This is an indicator the device is capable of receiving midi data. (In)

**O** This is an indicator the device is capable of transmitting midi data (Out)

**Instr** It's here that you nominate which of your instruments sets you want to use.

**D-name** This is the type of device you want to use. OOM2 can handle both JACK and ALSA midi. If you're using ALSA, the devices you can access that are connected or available on your computer will be listed by name. If you create a new JACK device, it will be created and you can name it as you want. It's this name that will appear in your track list as a port name.


**In** The midi In port, if capable of accepting midi data in, will give you a list of ports that can be used as a supply of midi data.

**Out** The midi outs for the port, if capable of sending midi data out, will give you a list of ports that can be used as the receiver of midi data. Once you select an output to connect to, the name will appear. You can only select 1 output name per port.


**In Ch** You can define here which midi channel you want the port to receive. *None* signifies the port will receive on all 16 channels, and is the default.


**Out Ch** *out of view* You can define here which midi channel you want the port to send. *None* signifies the port will send on all 16 channels, and is the default.


**State** *out of view* This describes the state of the port. when you've done it right, it will say OK!
<br />
<br />
[Home](https://github.com/ccherrett/oom/wiki) [QuickStart Manual](https://github.com/ccherrett/oom/wiki/Quick-Start-Manual)  [Installing OOM](https://github.com/ccherrett/oom/wiki/Installing-OOM)   [Getting started](https://github.com/ccherrett/oom/wiki/GettingStarted)  [The Composer](https://github.com/ccherrett/oom/wiki/The-Composer) [Pianoroll Editor](https://github.com/ccherrett/oom/wiki/PianoRoll-Editor)  [Mixer Window](https://github.com/ccherrett/oom/wiki/Mixer-Window)  [TrackView](https://github.com/ccherrett/oom/wiki/TrackView)  [Tracks](https://github.com/ccherrett/oom/wiki/Tracks)   [Patch Sequencer](https://github.com/ccherrett/oom/wiki/Patch-Sequencer)   Windows  [Instrument Sets](https://github.com/ccherrett/oom/wiki/Instrument-Sets)   [Shortcuts](https://github.com/ccherrett/oom/wiki/Shortcuts)   [Automation](https://github.com/ccherrett/oom/wiki/Automation)


[Creating a project](https://github.com/ccherrett/oom/wiki/Creating-a-project)
