[Home](https://github.com/ccherrett/oom/wiki)  [QuickStart Manual](https://github.com/ccherrett/oom/wiki/Quick-Start-Manual)   [Installing OOM](https://github.com/ccherrett/oom/wiki/Installing-OOM)   [Getting started](https://github.com/ccherrett/oom/wiki/GettingStarted)     [The Composer](https://github.com/ccherrett/oom/wiki/The-Composer)  [PianoRoll Editor](https://github.com/ccherrett/oom/wiki/PianoRoll-Editor)  [Mixer Window](https://github.com/ccherrett/oom/wiki/Mixer-Window)  [TrackView](https://github.com/ccherrett/oom/wiki/TrackView)  [Tracks](https://github.com/ccherrett/oom/wiki/Tracks)  [Patch Sequencer](https://github.com/ccherrett/oom/wiki/Patch-Sequencer)  [Windows](https://github.com/ccherrett/oom/wiki/Windows)  Instrument Sets [Shortcuts](https://github.com/ccherrett/oom/wiki/Shortcuts)   [Automation](https://github.com/ccherrett/oom/wiki/Automation)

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
**Instrument Sets Manager** OOM2 has an fundamental midi structure that relies on a instrument set. There are default instrument sets in OOM2, but the Instrument Sets Manager enables the user to build their own instruments sets, according to requirements. This window is a list of current instrument sets built by the user. In the window pictured, as an example, and as well as the default sets, there are 3 complete orchestral groups of instrument sets, 28, 40, and 128, so the number of sets you can create is, well, unlimited. OOM2 uses the *.idf format for instrument sets, and you can set the default directory to store your sets in the Global Settings menu.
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
<br />
**LinuxSampler and OOM2**
<br />
One of the more thankless tasks in setting up a big template is creating midi instrument maps, across more than one application. This is not only time consuming, but prone to error, as users have to replicate maps across apps, and the debugging process can often take as long as the map building itself. In OOM2, we've built a much more robust framework for using, and sending and receiving LSCP messages, using LinuxSampler's own .lscp format, to reduce the work involved.

The process works as follows:
The user creates a .lscp file, consisting of midi instrument maps for all their sample libraries, in both gig and SFZ formats if that's what they have, adds midi and audio devices, with the required numbers of ports for each, and channels, in which gig files are loaded and unloaded. This is a normal LS operation, and the user should end with the .lscp of their choice, complete with all the neccessary elements and functions.

We then open OOM2, and in the Midi menu, select **Edit Instrument** . The following dialog pops up.
<br />
[[https://github.com/ccherrett/oom/wiki/images/minst1.png]]
<br />
At the bottom the popup is a button marked **import instruments** . Press the button, and a further dialog opens.
[[https://github.com/ccherrett/oom/wiki/images/minst2.png]] 
<br />
This is your window into the automated function we've built to directly import your .lscp midi instrument maps into OOM2, and automatically create .idf instrument files for OOM2.
<br />
The elements in the window, and their functions, are:
<br />
[[https://github.com/ccherrett/oom/wiki/images/minst3.png|float]] These controls are the netcat and list functions to directly communicate with the LS server. As for any client that communicates with LS, the hostname and port number are required, and we've used the LS defaults in this example, as this will be the case for most users. On the right is the connect button, to make the connection to the LS server, and the list instruments button, which will display the entire list of instruments OOM2 has found, from reading the midi instrument maps loaded in the LS server. (Your loaded .lscp file)
<br />
[[https://github.com/ccherrett/oom/wiki/images/minst4.png|float]] These 2 value boxes are to regulate the import process, and can be set by the user to control how quickly, and how many times, the import function will search for, and attempt to extract the neccessary information from the gig file related to the instrument map. The first box, **Wait Timeout** , sets the number of seconds between each retry. The second box, **Retries**, determines the number of attempts made. We put these in for users, as no two of us will have exactly the same hardware, and speed of drive read, and CPU speed, will vary. If you're on a slower machine, then higher numbers will give the import function more chance of success the first time around, but if your import doesn't work the first time, simply select the instrument from the list, and import again. For those with faster machines, an example being 4 core, SSD sample lib drives, more RAM, etc, you can lower these numbers. Either way, you have the means to regulate the import process to your specific needs, and the chance to re-import the same file information, if the import doesn't work the first time. (Which is possible with very large gig files, or those whose information is a little tougher to read, and translate)
<br />
[[https://github.com/ccherrett/oom/wiki/images/minst5.png]]

This is your entire list of instruments read from your LS server lscp file instance. You can pick and choose in this list, by checking and unchecking boxes, which instruments you wish to import. The list works for multiple selections too, so if you're confident that your hardware is up to the task, you can check more than one. 
<br />
[[https://github.com/ccherrett/oom/wiki/images/minst6.png|float]] These are the controls to manage your import process. The **import** button starts the import process, after you've selected an instrument, or instruments, from your list. Once the import is complete, you press the **save** button to create an .idf from that import. The **close** button closes the dialog.

It's essential to note at this point, the use of ON_DEMAND_HOLD in LS when building your maps. The ON_DEMAND_HOLD function serves an important purpose for users who write, and add program changes to, sequencer based projects. User familiar with LS will know that as each patch is added to the project, LS loads that patch in a channel, and holds the pre-sample portion for it in RAM. This means we can use a series of patches in a channel and switch between them more or less instantly. It also means that LS RAM usage is steadily increased, the more patches we add, until we either have to restart LS, or run out of RAM, if the size of your library, and the pre-sample amounts for each gig file exceed the amount of RAM you have installed.

The Import function in OOM2 "tells" LS to load gig files, which it then reads from, creating your .idf, and extracting the keyrange and keyswitch information. Users are advised to keep an eye on RAM usage if they intend to import big midi instrument maps, an instrument at a time. When you reach the safe limit for your currently installed RAM, then close the dialog in OOM2, close OOM2 itself, restart LS, open OOM2, and continue with your next set of instrument imports. When you do this is dependent on how much RAM you have installed, and how big your sample library is. Common sense should prevail, as the import function, once used for your entire sample library instruments, gives you a complete set for OOM2, and the import function in the future may only be needed for minor adjustments, or modest additions to your library. 
<br />
Once the .idf is created, you'll have not only a mirror of the instrument from your .lscp file midi instrument map, but in the PR, the keyrange and any keyswitches for the imported gig file info will appear in the vertical keyboard, next to the PR main canvas. These are updated in realtime as you switch program changes during playback, so if you have program changes with different ranges added to your timeline, you'll have an instant reminder of the range and keyswitch info for that loaded patch. Highly useful for those with large sample libs, who can't quite remember the information for a rarely used patch, or just as importantly, the ranges of, for example, percussion instruments in gig files that have multiple areas on the keyboard, that are mapped in collections.
<br />
The OOM2 LS import function was created specifically to reduce the manual work involved in setting up mirrored instrument maps across LinuxSampler and OOM2, and was designed and built in-house, by the OpenOctaveTeam.

*Work in progress...*
<br />

[Home](https://github.com/ccherrett/oom/wiki)  [QuickStart Manual](https://github.com/ccherrett/oom/wiki/Quick-Start-Manual)   [Installing OOM](https://github.com/ccherrett/oom/wiki/Installing-OOM)   [Getting started](https://github.com/ccherrett/oom/wiki/GettingStarted)     [The Composer](https://github.com/ccherrett/oom/wiki/The-Composer)  [PianoRoll Editor](https://github.com/ccherrett/oom/wiki/PianoRoll-Editor)  [Mixer Window](https://github.com/ccherrett/oom/wiki/Mixer-Window)  [TrackView](https://github.com/ccherrett/oom/wiki/TrackView)  [Tracks](https://github.com/ccherrett/oom/wiki/Tracks)  [Patch Sequencer](https://github.com/ccherrett/oom/wiki/Patch-Sequencer)  [Windows](https://github.com/ccherrett/oom/wiki/Windows)  Instrument Sets  [Shortcuts](https://github.com/ccherrett/oom/wiki/Shortcuts)   [Automation](https://github.com/ccherrett/oom/wiki/Automation)


[Creating a project](https://github.com/ccherrett/oom/wiki/Creating-a-project)




























