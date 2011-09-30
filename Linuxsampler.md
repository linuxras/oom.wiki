Here at the OpenOctaveProject, an important part of of our professional workflow pipeline is Linuxsampler (LS), an opensource engine for Gig, SFZ, SF2 format files. Because we value LS so highly, and it's importance, we've created this quick guide to using LS. It's by no means complete or comprehensive, but may help new users to get on their way, using this excellent software. For a more detailed guide go to the LS website at:
<br />

**http://www.linuxsampler.org/**
<br />

and browse to documentation.
<br />
<br />

*This page contains the following sections:*

* **Overview**
* **New Midi Device**
* **New Audio Device**
* **Case 1, The Simple Sampler**
* **Case 2, The Complex Sampler**
* **Instrument Database**


<br />
<br />

<h2>Overview</h2>


[[https://github.com/ccherrett/oom/wiki/images/LSmain.png]]
<br />
<br />

If OOM2 is the musician's pallette, on which he paints his musical ideas, and creates his masterpieces, then Linuxsampler is the powerful engine, driving and managing large sample libs, or small ensembles equally well. There are a number of use cases and workflow preferences we could describe here, so we'll give a couple that may present the intent of a wide range of users. LS comes in 2 parts, the backend, which runs in the background on your computer, and the frontend, or user interface, that gives the user access to the backend, and enables him or her to edit LS parameters.
For an example of a user interface, and there are more than 1, we're using Fantasia, an excellent java interface for LS, written by Grigor Iliev.

The base UI components of Fantasia are:

[[https://github.com/ccherrett/oom/wiki/images/LStoolbar.png]]

This is the LS toolbar, containing menus and icons with which you can manage your LS configuration, load .lscp files, save midi-instrument maps, and many other functions.

<br />
[[https://github.com/ccherrett/oom/wiki/images/LSmidimaps.png|float]]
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
This section is where you build your midi maps, or create an orchestra of your required gig files, or both.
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
[[https://github.com/ccherrett/oom/wiki/images/LSchannels.png|float]]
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
Here in the centre of LS are your channel strip lanes. You have 8 to choose from, and can organise your created channels as you require.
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
[[https://github.com/ccherrett/oom/wiki/images/LSdevices.png|float]]
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
This is the LS devices section, where you create devices, in which you add the number of ports you require. LS has no arbitrary limits on how many you create, so your project can be as small or large as you want.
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

[[https://github.com/ccherrett/oom/wiki/images/LSkeyboard.png]]
<br />

This is the keyboard, which can be shown or hidden from view. It's a useful tool for those who may not use a hardware midi keyboard, or simply wish to test gig files in channels, to give just 2 examples. Click on the keys with the mouse, or use your midi keyboard as an input device.
<br />
<br />
<br />
<h2>New Configuration</h2>


Starting with a blank canvas, a configuration file, which is an *.lscp file in LS, can be created in Fantasia. The user begins with creating the required number of devices and ports he will require. These can be modified at any time, so a general idea of you want can be a good place to start.



<h2>New Midi Device</h2>

<br />
To create a midi device, press the "power" button icon [[https://github.com/ccherrett/oom/wiki/images/LSmididevice1powericon.png]] in the top left of the midi section.
<br />
The window will open into a dialog, in which you can set your parameters for the new midi device.
<br />
[[https://github.com/ccherrett/oom/wiki/images/LSmididevice1.png|float]]
From the top, we can see the **DRIVER** dropdown list, and in this example, we've chosen Jack as the midi format. Depending on how you compiled LS in Linux, you can also choose from Alsa and Arts.

Next is the checkbox to make the device **ACTIVE**. We obviously want to tick this to use the device.

Next is the **NAME** of the midi device. You can choose your own, and in the examples to follow, we've created 2 midi devices, entitled *Linuxsampler* and *Linuxsampler1* . You can add as many devices as you want, and name them anything you like provided no two devices have the same name. 

Under the name, is the **PORTS** configuration. In keeping with LS's design of no arbitrary limits where possible, you can add as many ports to the devices as you want, within any restrictions that might be present based on your hardware capability.

And finally, two buttons, labelled **Create** and **Cancel**. Select create to create the device you've built, or Cancel to quit the device configuration.
<br />
[[https://github.com/ccherrett/oom/wiki/images/LSmididevice2.png|float]]
Here's our newly created device, showing the configuration of the new device, entitled "Linuxsampler". Should you required more ports, simply increase the number in the value box. The port we've created can be renamed to anything you like, by double clicking on the port name itself in the **NAME** line.
<br />
Note that a new line has appeared, which is **JACK_BINDINGS**. For those who have a static template.lscp of some sort, and are using the same devices all the time, but not necessarily using OOM, you can bind midi ports direct to any currently running midi device, a list of which you'll see when you click on the box. *Be aware that if you bind multiple ports to the same jackmidi input device, then any midi data you feed into LS will play on all those ports at once.*

<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<h2>New Audio Device</h2>


<br />
[[https://github.com/ccherrett/oom/wiki/images/LSaudiodevice1.png|float]]
The same procedure follows for creating an audio device. Press the power button, and a dialog will appear enabling the configuration of your audio device, and once again, you can create as many devices as your hardware will handle.

At the top of the dialog is the **DRIVER** dropdown list, and here we've chosen Jack.

Next is the **ACTIVE** checkbox.

After that is the number of **CHANNELS** you can enable for the device. Channel strips in LS can be mono or stereo, so take some time to figure out what you're likely to need, then define the number of channels for your device. *There is no left and right when deciding how many channels you want, only the total number*.

Next is the **NAME** line, and as for midi devices, you can decide what to name your audio device.

Next is the **SAMPLERATE** line, which you can set to your requirements. When using LS with jack, it's often a good idea to match samplerates where possible, reducing the resampling on the fly required. Many soundcards in Linux have a default samplerate of 48000, so check your local soundcard parameters, and see what samplerate you're currently running.

Now you're ready to create your audio device, or cancel it. Click on **create** or **cancel** .
<br />
<br />
<br />
[[https://github.com/ccherrett/oom/wiki/images/LSaudiodevice2.png|float]]
Your device is created, and you can see what you've chosen as the configuration.

The Name of the device and the samplerate were set during creation, and can't be changed unless you destroy the device and build another one, but the number of channels at the top of the device dialog can be changed at will. 

At any time you can change the channel name, in the **NAME** line to something you'll recognize easily. This is more than useful when you have a lot of channels.

Next you'll see the **IS_MIX_CHANNEL** checkbox.

Finally, we have the **JACK_BINDINGS** dropdown list, in which you'll see currently running inputs to which you can bind LS channel outputs, per channel, when you click on the box.
<br />
<br />
<br />
<br />
<br />
<br />
<br />
At this point we diverge into two directions. The first is using LS as a simple sampler where GIG, SFZ, or SF2 files are loaded directly into channel strips, and the second is a more complex configuration using midi maps to create a bank and patch structure with which channels can load different files when triggered with bank and program change messages from OOM2. (or your midi keyboard, if it has this capability)
<br />
<br />


<h2>Case 1, The Simple Sampler</h2>


<br />
LS serves a strong role as a simple sampler, where GIG, SFZ, and SF2 files are loaded directly into channels. If the user has the hardware capability, with sufficient RAM, fast hard drives, and multiple core CPU's, a simple sampler structure can be significant in size, and with multiple ports, and channel strips covering a wide range of usage. A typical setup, with a dual core AMD, 4GB of RAM, and 2 x 7,200 rpm HD dedicated to sample libs, with 64mb of cache each, can run a large template effortlessly. (As tested here at the OpenOctaveProject) More powerful, and faster hardware, will yield even better results in a decently tuned system, where the "bloat" of multiple GUI heavy apps and Window Managers, are reduced where possible, leaving the hardware resource to more efficiently run LS, and other audio related apps.
<br />
<br />
[[https://github.com/ccherrett/oom/wiki/images/LSchannelstrip1.png]]
To create a new channel, press the power button, in the centre vertical column in Fantasia. A new channel strip will appear.
<br />

[[https://github.com/ccherrett/oom/wiki/images/LSchannelstrip2.png|float]]
<br />
The channel strip has been created, and the component parts are as follows:
<br />
<br />
<br />
<br />
<br />
[[https://github.com/ccherrett/oom/wiki/images/LSchannelstrip2powericon.png|float]]
This button when lit means the channel is active. When you click on a lit button, you will delete the channel strip, after being prompted by a popup dialog box, asking you if this is really what you intend.
<br />
<br />
<br />
[[https://github.com/ccherrett/oom/wiki/images/LSchannelstrip2load.png|float]]
This is where you load your instrument into the channel. click on the strip and a dialog will open up asking you how you want to load the instrument, from your prebuilt orchestra, the database, or from a file directory. 
<br />
<br />
<br />
[[https://github.com/ccherrett/oom/wiki/images/LSchannelstrip2parameters.png|float]]
In this section of the channel strip are 4 settings. 
<br />
<br />
**FX sends** this opens a dialog where you can create FX sends for the channel strip, that can be controlled by user defined midi CC numbers.


**Gig engine** This dropdown selection box lists the engine types you can use for the strip, GIG, SFZ, or SF2. You can only use one engine type for a channel strip.

**--/--** This component shows the number of voices you're using for the strip, when a loaded instrument is playing. **--/--** means the strip is not playing anything at the moment.

**0dB** This function shows the dB value set for the channel strip.
<br />
<br />
<br />
[[https://github.com/ccherrett/oom/wiki/images/LSchannelstrip2values.png|float]]
In this section you have **mute** and **solo** , which locally affect the state of the channel strip, the **volume** knob, with which you can set the volume for the channel strip, and the **options** button, which shows or hides additional midi and audio options.
<br />
<br />
<br />
[[https://github.com/ccherrett/oom/wiki/images/LSchannelstrip2options.png|float]]
This is the options section of the channel strip where you define midi and audio settings.
<br />
<br />
<br />
**Midi Input** This section deals with midi input parameters. From the left is: 
<br />
**0** The device number with a drop down box to select another device if you've created more than one. 

**midi...** The midi port name, with a drop down box listing the ports you've created for that device. 

**Channel 1** The midi channel number for the channel strip, which can be 1-16, and All.
<br />

**Midi Instrument Map** This value and drop down box deals with assigning a midi map to the channel strip, and will be covered more thoroughly in the second of our use cases.
<br />

**Audio Output**
<br />
It's here that you'll assign audio outputs for the strip.

**0** followed by an arrow. This is the audio device assigned to the track.

**CR** Press this button and a dialog will appear in which you can define audio output for the channel strip. Note that the default is stereo, meaning you may see something like 0 and 1. If you want the strip to be mono, assign the same number to both outputs.





<h2>Case 2, The Complex Sampler</h2>



As well as the simple configuration described in Case 1, LS is more than capable of taking on a complex role, using bank and patch changes to switch out loaded gig files from channels and replacing them with new ones. In order to understand this further, it's important to note the following:
<br />
When creating a midi map, and laying out the instruments, their load state, and how they behave, can be one of 4 definitions.
The user creates a new midi map with a name in the top left section of Fantasia, using the **MIDI Instruments** tab. Below that is the working area for creating the maps themselves, and using the new addition button, the user opens the **Midi Instrument Wizard** dialog.
<br />
[[https://github.com/ccherrett/oom/wiki/images/LSnewmidimapdialog.png|float]]
<br />
<br />
<br />
<br />
The components are relatively self-explanatory, with file loading, an index list for gig files that contain more than one instrument/articulation, the engine type, and the **Load Mode** . It's here in the load mode that we can see the 4 definitions of loaded sample behaviour.
<br />
<br />
<br />
<br />
<br />
<br />
<br />
The load mode functions are as follows:

**Persistent** This is the state for loading a sample that is not a default, but is persistent in it's determination to stay loaded in the channel. 

**Default** This is the state for loading a default gig file/index that gets loaded by default when the LS *.lscp file is loaded (The * defines "some" file name)

**ON_DEMAND** This is, in essence, a non-live state, where a sample will only be loaded when called upon. When another sample is requested for the same channel, the previous sample is unloaded, not only from the channel, but it's pre-sample portion is unloaded from RAM as well, freeing up resource. 

For sequencer based bank and patch changes sent to an ON_DEMAND gig file, there is an obviously delay while the old sample is unloaded, and the new sample is loaded, and this may prove unsuitable for accurate playback, where quick switching between bank and patch changes means the gig file doesn't have time to load before the next one is called. 

ON_DEMAND is ideal for those users who record from a sampler directly into an OOM2 audio track, using the midi keyboard input to switch banks and patches, but only recording audio, and not midi. The time it takes to load a gig file is fairly short, but with enough delay that the user can prepare himself for recording straight audio from his live playing.

**ON_DEMAND_HOLD** This is, one could say, the *sequencer* mode, where samples are loaded, and stay loaded, that is, their pre-sample portion that is loaded in RAM stays there, so the user can make multiple bank and patch changes in the same channel once all the gigs have been loaded, and any bank and patch changes from there are instant, with no delay in file playback even when issued with closely stacked bank and program changes. So the user can operate many gig files from the same track in OOM2, switching banks and patches, and the playback is accurate, with every event being played as it should. For big scores, and lots of tracks, the user should note that even if multiple articulations are called from a single gig file that's loaded, LS only concerns itself with loaded the pre-sample for the file, so does so as a single instance, no matter how many times that file is used, in multiple channels if requested. The user should also note that as ON_DEMAND_HOLD retains the pre-sample portion, if the user continues to load different gig files, then the RAM usage will increase accordingly, so it's worth keeping an eye on the RAM in something like Htop, just to make sure you keep within a reasonable usage amount. At the OpenOctaveProject, we've tested LS with some sizable configurations, using lots of gig files, and LS remains remarkably efficient. RAM resources are finite, and if you keep loading gig files, you will eventually run out.

<br />
<br />
Now load mode has been explained, we'll continue with creating a new bank and patch for the midi map.
<br />

[[https://github.com/ccherrett/oom/wiki/images/LSnewmidimapdialog2.png|float]]
<br />
In the picture, we can see a flute gig file has been selected from our sample directory, and that gig file contains multiple indexes. We choose the one we want, check we have the right engine (gig in this case), check the load mode, and then go to the next window to define a bank and patch number for this instrument.
<br />
<br />
<br />
<br />
<br />
<br />
<br />
[[https://github.com/ccherrett/oom/wiki/images/LSnewmidimapdialog3.png|float]]
<br />
In the final dialog for creating a new bank and patch, we can see the name of our selected instrument, the volume slider for that instrument, should we wish to adjust it, the name of the map we're assigning the patch to, the bank value box, and the program value box. when we're sure we have it right, we press the fnish button, and our new bank and patch is created. For subsequent patches which we want to add to the same bank, in the same running session of Fantasia, the patch numbers will increase incrementally for each new patch we add. Be aware that if you mess one up, and delete it, the incremental function will not automatically step back one patch number, so check this carefully when you continue on.
<br />
<br />
It's usually tough enough building large bank and patch maps, without having to do it over and again. In LS, in the Actions menu at the top left of Fantasia, you'll see the export command, and a list appears to the right of that in which you'll see the item, **Midi Instrument maps**. Select it, and save your complete midi map as an .lscp file without the added devices. This is your backup, and it would make sense (it does here) to save this file in more than one location, so you don't have to build the complete map again. 
<br />
<br />
<br />
[[https://github.com/ccherrett/oom/wiki/images/LSmidimaps.png|float]]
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
You can now go on with creating the rest of your map, and as you can see in this picture, the midi map has many entries, each one structured with banks and patches.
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
[[https://github.com/ccherrett/oom/wiki/images/LSnewmidimapdialog4.png|float]]
<br />
<br />
<br />
<br />
In the above picture, in the Midi Instrument Map section, we've loaded a midi map called test. When OOM2 sends bank and patch change data to this channel, the patches listed in the map will respond, and change to a new patch. 
<br />
<br />
<br />
There's one more task to do here, and that's save not only our midimap in a separate file, but save our new test.lscp file as well. Using the Hard Drive icon at the top left of the app, we can save the project into the directory of our choice. As our project for examples is called *test*, we're going to save this as *test.lscp*, in a directory/folder we've created called templates. .lscp files are just data, and have no significant size, so using a templates directory/folder on out home drive is of little concern. Be sure to regularly save this folder somewhere else, as a backup.
<br />
<br />
**Running your LS template from a terminal**
<br />
<br />
As we've created our LS template successfully, we can now take advantage of the backend/GUI structure of Linuxsampler, and leave the GUI out, running our test.lscp file from a terminal, and save valuable CPU cycles in the process of doing so.
<br />
This is a simple process requiring just 2 terminals. First, and after you have JACK up and running, open a terminal, and type:
<br />
linuxsampler
<br />
This starts the LS backend.
<br />
<br />
Now open the 2nd terminal, and using test.lsp as our example, we use the cat command to read firstly the path to our test.lscp file, then issue a netcat command to LS.
My test.lscp is in my home directory, in a folder called templates, so the cat command in the terminal will look like this:
<br />
<br />
cat /home/myname/templates/test.lscp | nc localhost 8888
<br />
<br />
The nc stands for netcat, and localhost represents the computer/ip linuxsampler is installed on. If i had linuxsampler installed on another machine inside my LAN, with an ip, for example, of 127.0.0.10, then my command would look like this:
<br />
<br />
cat /home/myname/templates/test.lscp | nc 127.0.0.10 8888
<br />
<br />
The linuxsampler backend can be run from anywhere as long as we can issue netcat commands to it, so LS can load the contents of the test.lscp file. This is particularly useful in a LAN where the user seeks to spread the load of running a DAW environment across his LAN, or to use a modern phrase, his "local cloud".



<h2>Instrument Database</h2>

Linuxsampler comes with an Instrument Database feature, enabling the user to manage his or collection of gig and SFZ files, in a structured framework that's easy to use, and from which complex and large bank and patch midimaps can be constructed.

The DB is a compile time option from source, and the default is on, that is the DB will be built without any prompting by the user. You can add a switch to the configure phase that will exclude the DB from your build.There is a further switch to set the location of the db, but in this example we're following the default.

When you've built LS, a file called **instruments.db** has been added in the directory /var/lib/linuxsampler. You'll need to change permissions for this file in some cases, but to make things easier, the LS team have included a runtime switch option that will start Linuxsampler with a user specified location for the db.

To locate your instrument DB in the Home directory, as single user access:

Go to the /var/lib/linuxsampler directory and copy **instruments.db**. Paste it in your Home directory, and set the permissions accordingly, so you the user can access and edit the DB.

Start LinuxSampler with the following:

$    linuxsampler --instruments-db-location=/path/to/the location/of/instruments.db

In our setup, we use a directory in HOME called **oofactory** to store important OOM files, so the command would read:


$ linuxsampler --instruments-db-location=/home/alex/oofactory/instruments.db

When the linuxsampler backend has started, you can then open Fantasia, and have immediate and editable access to your database.

<h3>Building Midimaps with the DB</h3>

Once you've populated the DB with your GIG and SFZ collection, from your drive or drives, building midimaps becomes a lot easier than adding banks and patches one at a time. 

Create a midimap, then go to the DB, and selected the instruments you want in that map, using the SHIFT and CTRL modifiers to make multiple selections. Once you've highlighted what you want, right click to select the midimap you want the patches to go into. A new dialog appears where you set the bank and patch number for the first patch you wish to add, and there's a checkbox that when enabled, will automatically add the remaining patches sequentially from that initial bank and patch setting. Check the box, and hit OK. The map is automatically populated. If you wish to add multiple banks with patches to the same maps, then simply follow the process again, setting the bank and patch number for the first selection, as, for example, the next bank number.

The Linuxsampler Database feature is a powerful one, and saves a lot of time when creating large midimap collections for use in OOM.

*work in progress......*
