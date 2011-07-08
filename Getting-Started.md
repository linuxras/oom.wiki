[Home](https://github.com/ccherrett/oom/wiki)  [Installing OOM](https://github.com/ccherrett/oom/wiki/Installing-OOM)  **Getting started**  [The Composer](https://github.com/ccherrett/oom/wiki/The-Composer)
[PianoRoll Editor](https://github.com/ccherrett/oom/wiki/PianoRoll-Editor)    [Mixer Window](https://github.com/ccherrett/oom/wiki/Mixer-Window)    [TrackView](https://github.com/ccherrett/oom/wiki/TrackView)    [Tracks](https://github.com/ccherrett/oom/wiki/Tracks)    [Patch Sequencer](https://github.com/ccherrett/oom/wiki/Patch-Sequencer)   [Windows](https://github.com/ccherrett/oom/wiki/Windows)   [Instrument Sets](https://github.com/ccherrett/oom/wiki/Instrument-Sets)   [Shortcuts](https://github.com/ccherrett/oom/wiki/Shortcuts)  [Creating a project](https://github.com/ccherrett/oom/wiki/Creating-a-project)   [Automation](https://github.com/ccherrett/oom/wiki/Automation)



Once you have OOM installed, it's a good idea to have a look at our Windows section in the manual to familiarise yourself with the basic windows, and functions of the programme.

 

The OOM project structure is fairly simple, but does require some pre-configuration from the user. 

We'll start with the structure of a functioning

**Midi track**

Each midi track requires an instrument set. OOM has a general midi (GM) set as default, but if you're using sample libraries in Linuxsampler, as our example here, and you've created a bank and patch based midi map in LinuxSampler, then you can import that LS map into OOM, and create a mirrored instrument set. Creating this type of Instrument set is explained here, in more detail.

With instrument sets created, and ready for use, the next step is the Connections Manager, your OOM admin dialog. It can be opened from the menu "Settings", or with the hotkey F2. (ESC closes the window) A more detailed explanation of the Connections Manager can be found here.

In the Midi Port tab of the Connection Manager, the user begins creating a port, adding an instrument set, then creating a device, either jack or alsa, and naming the device to suit.

As most hardware devices are ALSA based, it's reasonable to assume that creating an ALSA device is going to be an input, in most cases. We'll use this as our current example, so moving to the left of the instrument set named for this port, we find 3 dark or green buttons, or indicators. These represent Control device data, input and output, or N I and O. We'll select I for our input, and ensure the others are turned off. (Green represents active, and dark is inactive.)

We will also assume here that the input device is a midi keyboard of some sort, with Midi Channel 1 as it's default transmit channel.

This is our midi input port.

We want to transmit midi out from OOM into an external sampler, in this case, Linuxsampler, so we'll need the first of what may be many output ports.

Use the same process of creating a port, load an instrument set, and as this is an output port, select O (out) as the active button, and render N and I inactive.  Asn an example, our instrument set is called 1stviolins.

Create a device, and in this case, we're going to create a jack midi device, and name it 1stviolins, the same as our instrument set. As an output port/device, we'll require something to port to externally, so we go to the Outs column, and click on the arrow. A list od available jack ports will appear, and we choose one for our port/device.

With an input port, and and output port created, it's time to move onto creating a midi track.

In the blank Composer track column, right click, and a menu will appear, listing a selection of track types. Choose midi, and a track will appear. (the hotkey is Shift + M) Go to the Orchestra Pit dock on the left of the window, and click on the Conductor tab, then tick the checkbox at the bottom, called "Advanced." It's here that you assign your created input and output ports to the track.

[[https://github.com/ccherrett/oom/wiki/images/advanced1.png]]

 In the picture above, the output port is shown as port 5:combined-1VL, and below that is the output midi channel you select for this track. In OOM, each track equals a single midi channel. Below that is the In button. When you press this, it shows a list of ports you can choose from to input into OOM. Select one, and in our case it will be the midi keyboard.

[[https://github.com/ccherrett/oom/wiki/images/advanced2.png]] 

 This picture has been condensed from a large menu for an orchestral template. But it shows the input port as an ALSA usb midi keyboard "MK-249 USB keyboard MIDI 1", and to the right of that the channel selected as input to the track in OOM, as channel 1.

Note: OOM is a generic DAW with the capability of using both jack and alsa ports, in and out, and mixed if desired.

Note that in the right hand list, there an entry called " Set Global Channel 1". This entry is based on the assumption that the user will likely input to OOM for all tracks from a single keyboard, on channel 1, so when this entry is checked, it will set all midi tracks as input Midi Channel 1.

In the event that users have 2 midi keyboards, for example, 1 for inputting notes and recording midi, and the other to control CC parameters, or keyswitches to select patches, then each input device should be set to Global channel 1. The same is true for any combination or number of midi hardware or software devices that the user wants to use for input. Set each device in turn to input, and use the Global Channel 1 entry to have them transmit into OOM, all on channel 1.

[[https://github.com/ccherrett/oom/wiki/images/advanced3.png]]
 

In the next picture, and this is for the same track, we can see the patch and patch sequencer windows showing the instrument set assigned to the port we're using for this track. In this example, it's a 1stviolins .idf, and the top panel picture clearly shows separate articulation groups that contain patches assigned to each group by articulation. This particular example .idf was taken directly from a LinuxSampler .lscp file, using the Import function, and is a mirror of the midi map for this instrument in LS. This saves a lot of time when setting up a sample library based studio, but is equally as useful for more modest use. See here for a more detailed explanation of building instrument sets from Linuxsampler midi maps.

 

Now we have a midi track set up, with an instrument set, an input port, and an output port, with a user specified midi channel.

If you wish to add additional midi tracks then repeat the above process as many times as required.

_User Tip: At OpenOctave we use OOM to write music with, not just code the app,  and we saved time by adding all the midi tracks first, naming them, then opening the advanced tab and, highlighting each track in turn, set the output port for each track. When we'd done that, we went back into one track, and using the Global channel 1 entry, added the input device to all tracks at once. We're using large orchestral templates setup in a "master" template, so there's lots of tracks to add and configure. It may not come as a surprise to fellow users that we decided to add a global input feature for all those tracks at once, instead of tediously doing it one track at a time...._

 

**Audio Track**

As previously explained we use OOM for orchestral and fim scoring. Like most Daws, OOM can be used for many type of recording and creating, and in OOM, the audio structure is linear, from input busses, to the Master output, as it is for Midi, from input port to output port.

The first step is creating input buss/tracks to accept audio into OOM.

We go to the Views tab in the Orchestra Pit dock, and in the top window, called Views, click on the entry called Inputs view. The track view will now change, and you'll have an empty track column. right click in the column and select Input track from the list. (shortcut is Shift + I) An input track will appear, and it will do so in a muted state. Name the track, save the project, then open the Connections Manager again (F2), and click on the Audio Connections tab. Your input will be listed in the centre panel. Any audio output channels from currently running external apps, like LinuxSampler, will appear in the left hand panel. Select your input port in the middle, then select the port you wish to capture coming into OOM, in the left hand panel. If the connection is valid, then you'll see the button marked connect, highlight Green. Click on it, and a new port connection will appear in the bottom panel, showing you have made a successful connection. (The ESC key closes the connections manager)

An input connection into OOM is now created, and can be routed to audio track, audio busses, the master track, or a combination of these.

Now we have an input, we click OFF the input view, and in the track column, we add an audio track, using right click. (Shortcut for an audio track is **Shift + W** ) Name the track as you want, and save the project.

Open the Connection Manager again. In the audio tab, a new entry has appeared in the middle panel which is your newly created Audio track. Highlight it, and then look in the left hand panel for your input track. Select that, and press the Green connect button. You'll see a new connection appear in the bottom panel.

By default, creating an audio track ensures it's outputs route directly to the Master output. If you want to route your audio to a buss, then the Master, you'll need to create a Buss track. Go to the track column, right click, add a Buss track (shortcut is **Shift + G** ), click on the Views panel in the Orchestral Pit, and check the entry Buss Views. Open the connection manager ( **F2** ) if you haven't left it open, and in the middle column, you'll see your newly created Buss track. As for an audio track, or an input, your selected object has inputs on the left and outputs on the right. Select the Buss, and in the input panel, select your audio track, then click connect. A new entry will appear in the bottom panel.

_Reminder: your audio track is still routed to Master, so select the audio track in the middle column, to show its connections, then go to the bottom panel, select the audio track to Master connection, and press the remove button. Your audio track is now routed only to the Buss. Reselect the Buss entry in the middle column, select Master as output, and click connect under the right hand panel. Your Buss is now routed to the Master._

The audio signal, into OOM, and out of OOM, is now complete. From the Input buss, to the Audio track, to the Buss, to the Master Out.

One last task remains, and that is unmuting the input buss. Select the Inputs view in the Orchestra Pit Views tab, and when the input appears, unmute it.

This is a walkthrough for the creation of a single audio signal path. When creating multiples of each audio object, it makes sense to do each type at a time, and considerably speed up the project creation process.




 

Work in progress.......

[Home](https://github.com/ccherrett/oom/wiki)   [Installing OOM](https://github.com/ccherrett/oom/wiki/Installing-OOM)  **Getting started**  [The Composer](https://github.com/ccherrett/oom/wiki/The-Composer)
[PianoRoll Editor](https://github.com/ccherrett/oom/wiki/PianoRoll-Editor)    [Mixer Window](https://github.com/ccherrett/oom/wiki/Mixer-Window)    [TrackView](https://github.com/ccherrett/oom/wiki/TrackView)    [Tracks](https://github.com/ccherrett/oom/wiki/Tracks)    [Patch Sequencer](https://github.com/ccherrett/oom/wiki/Patch-Sequencer)   [Windows](https://github.com/ccherrett/oom/wiki/Windows)   [Instrument Sets](https://github.com/ccherrett/oom/wiki/Instrument-Sets)   [Shortcuts](https://github.com/ccherrett/oom/wiki/Shortcuts)  [Creating a project](https://github.com/ccherrett/oom/wiki/Creating-a-project)