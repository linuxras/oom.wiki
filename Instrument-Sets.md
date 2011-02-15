[Getting started](https://github.com/ccherrett/oom/wiki/GettingStarted)  [QuickStart Manual](https://github.com/ccherrett/oom/wiki/Quick-Start-Manual)   [Arranger Window](https://github.com/ccherrett/oom/wiki/Arranger-window)  [PianoRoll Editor](https://github.com/ccherrett/oom/wiki/PianoRoll-Editor)  [Drum Editor](https://github.com/ccherrett/oom/wiki/Drum-Editor)  [Mixer Window](https://github.com/ccherrett/oom/wiki/Mixer-Window)  [TrackView](https://github.com/ccherrett/oom/wiki/TrackView)  [Tracks](https://github.com/ccherrett/oom/wiki/Tracks)  [Patch Sequencer](https://github.com/ccherrett/oom/wiki/Patch-Sequencer)  [Windows](https://github.com/ccherrett/oom/wiki/Windows)  [Shortcuts](https://github.com/ccherrett/oom/wiki/Shortcuts)   [Automation](https://github.com/ccherrett/oom/wiki/Automation)

[Creating a project](https://github.com/ccherrett/oom/wiki/Creating-a-project)
<br />
**Instrument Sets**

OOM2 has a powerful feature called instruments sets. This is a complete file you save for each instrument you choose to build, and although there are some default instrument set (IDF) files that come with OOM2 for many instrument brands, we'll concern ourselves here with building our own.
<br />
To start the process, we go to the Midi menu, and select the **Edit Instrument** option. A popup window will open that looks like this:
<br />
[[https://github.com/ccherrett/oom/wiki/images/mie1.png]]
<br />
The sections of the Instrument Set manager are as follows:
<br />
**Instrument Sets Manager**


[[https://github.com/ccherrett/oom/wiki/images/mie2.png|float]]
<br />
**Intrument Sets Manager** OOM2 has an fundamental midi structure that relies on a instrument set. There are default instrument sets in OOM2, but the Instrument Sets Manager enables the user to build their own instruments sets, according to requirements. This window is a list of current instrument sets built by the user. In the window pictured, as an example, and as well as the default sets, there are 3 complete orchestral groups of instrument sets, 28, 40, and 128, so the number of sets you can create is, well, unlimited. OOM2 uses the *.idf format for instrument sets, and you can set the default directory to store your sets in the Global Settings menu.
<br />
When you create ports in the Midi Port Manager, you'll use one of these instruments as part of the port, and in the track, the groups and patches sets you've built will appear in the track's patch drop down list. Be sure to save your instrument set after building it, and using common sense when naming your set.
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
The right hand panel of the Instrument set window has 3 tabs, Patch, Controller and sysex:
<br />
<br />
**The Patches Panel**
<br />
[[https://github.com/ccherrett/oom/wiki/images/mie4.png]]
<br />
<br />
**The Controller Panel**
<br />
[[https://github.com/ccherrett/oom/wiki/images/mie3.png]]
<br />
<br />
**The Sysex Panel**
<br />
[[https://github.com/ccherrett/oom/wiki/images/mie5.png]]
<br />
<br />
**Create an instrument**
<br />
[[https://github.com/ccherrett/oom/wiki/images/mie6.png|float]]
<br />
<br />
<br />
<br />
<br />
<br />
To create an instrument set, select New, then add a name of your choice. We've called our instrument **test1**. It's now added to our instrument set list.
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
[[https://github.com/ccherrett/oom/wiki/images/mie7.png]]
<br />
<br />
In our patch window, we see a list window, and a set of options on the right. In OOM2 you can organise your patches into what's called groups, for easier management, regardless of bank and patch numbers. The group is more or less just a container to fill.
<br />
<br />
[[https://github.com/ccherrett/oom/wiki/images/mie8.png|float]]
<br />
Here we've added a group, by clicking the **New Group** button and called it **legato**. You can add as many groups as you want, to suit your particular needs. We now have an empty "container" ready to fill.
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
[[https://github.com/ccherrett/oom/wiki/images/mie9.png|float]]
<br />
<br />
<br />
<br />
<br />
Now we start populating our group with patches. Here we've added a new patch, using the **Add patch** button, and called it **1stviolins Up bow**. Note that the patch has the parameters High Bank (MSB), Low Bank (LSB), and Program. Each is set to 1, as want the patch to be the first patch of the first bank, of the first bank. When we add another patch, the banks will remain the same and the patch number will increase sequentially, and so on.
<br />
<br />
<br />
<br />
<br />
<br />
<br />
[[https://github.com/ccherrett/oom/wiki/images/mie10.png|float]]
<br />
<br />
<br />
<br />
<br />
<br />
We've now added more patches to our group, with each new patch getting the next patch number in turn. It's common sense when adding groups and patches to make the names concise and compact. If you create a project that has many bank and program changes, you'll soon recognise the value.
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
<br />
[[https://github.com/ccherrett/oom/wiki/images/mie11.png|float]] 
<br />
<br />
<br />
<br />
<br />
<br />
<br />
When you've added groups and patches to suit your needs for that instrument set, click on the **Controller tab** and it opens into the controller parameters for your set. The CC definitions you set here will appear in a quick list drop down menu in the PianoRoll Editor, when you create a controller lane for added events, so choose the types you will use most often. *Volume and Velocity controller lanes appear by default in the PR*.
<br />
<br />
*Make sure you save your instrument set.** *You will be prompted to do this.*
<br />
You can now build more instrument sets to your requirements. In the **Midi Ports Manager**, in the menu **Global Settings**, you'll now find your instrument sets available to you to associate with a chosen port.
<br />
By default, Instrument Sets are stored in ~/.config/OOMidi/Instruments. It's recommended you keep this as it is, but you can change it if required, in the Global Settings menu, under the MIDI tab.
<br />
*Work in progress...*
<br />

[Getting started](https://github.com/ccherrett/oom/wiki/GettingStarted)   [QuickStart Manual](https://github.com/ccherrett/oom/wiki/Quick-Start-Manual)  [Arranger Window](https://github.com/ccherrett/oom/wiki/Arranger-window)  [PianoRoll Editor](https://github.com/ccherrett/oom/wiki/PianoRoll-Editor)  [Drum Editor](https://github.com/ccherrett/oom/wiki/Drum-Editor)  [Mixer Window](https://github.com/ccherrett/oom/wiki/Mixer-Window)  [TrackView](https://github.com/ccherrett/oom/wiki/TrackView)  [Tracks](https://github.com/ccherrett/oom/wiki/Tracks)  [Patch Sequencer](https://github.com/ccherrett/oom/wiki/Patch-Sequencer)  [Windows](https://github.com/ccherrett/oom/wiki/Windows)  [Shortcuts](https://github.com/ccherrett/oom/wiki/Shortcuts)   [Automation](https://github.com/ccherrett/oom/wiki/Automation)


[Creating a project](https://github.com/ccherrett/oom/wiki/Creating-a-project)




























