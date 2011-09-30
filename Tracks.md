The OOM design structure is by track type. In addition to this, track types can be viewed as mixer strips, not only in the Mixer and MixerDock, but in the Orchestra Pit as well, by clicking on the Mixer tab..

Tracks are colour coded for easy identification, so the user will quickly identify what type of track they're looking at. The Track header colour matches the track's associated mixer strip, so retaining a continuity of visual recognition. 

In addition the above, Midi and Audio track parts can be organised visually using OOM colour scheme by setting the default part colour in the track header rightclick menu. Part colours can be changed at anytime, and you can have more than one part colour in the same track.

See the section at the bottom of this page for the OOM track and part colour scheme selections.


*Please note this is the longest page in the wiki, as there are many images, and although some information is repeated, we've endeavored to keep track specifics as independent as possible per track type.*

*This page contains the following sections:*

* **Midi Track**
* **Audio Track**
* **Input Buss**
* **Audio Buss**
* **Output Buss**
* **MASTER Buss**
* **Aux Buss**
* **Midi Mixer Strip**
* **Audio Mixer Strip**
* **Input Buss Mixer Strip**
* **Audio Buss Mixer Strip**
* **Output Buss Mixer Strip**
* **MASTER Buss Mixer Strip**
* **Aux Buss Mixer Strip**
* **Track and Part Colours**



<h2>Midi Track</h2>

[[https://github.com/ccherrett/oom/wiki/images/track-header-midi-new.png]]

[[https://github.com/ccherrett/oom/wiki/images/track-header-midi-active.png]]

An OOM Midi track header has the following elements:

**Name** Change the name of the track by rightclicking on the track header, and selecting **Rename Track**.

On the left of the Header is the **Pan** knob.

In the center of the header is the functions bar, the functions for which are as follows:

 

 An OOM midi track is single midi channel, and inputs and outputs are set in the Advanced section of the Conductor tab in the Orchestra Pit. See this wiki page for setting up the input and output for a midi track:

[ **Creating a project/Creating Midi Ports** ](https://github.com/ccherrett/oom/wiki/Creating-a-project)

A midi track has a rightclick menu which is as follows:

[[https://github.com/ccherrett/oom/wiki/images/track-header-midi-1.png]]

The first entry leads to a directory list with sub-menus for Track Colour selection. See the section **Track and Part Colours** at the bottom of this page for our extensive range of OOM scheme colours.

**Add Track** This entry leads to a sub-menu of track types, where you can add a track to your project.
The sub-menu for Add Track is:

[[https://github.com/ccherrett/oom/wiki/images/track-audio-menu-3.png]]

**Rename Track** This action enables the track name to be changed.

**Delete Track** This action deletes the track.

**Select All Tracks** This action selects all tracks in the current view. The shortcut is **Meta + A** (We assume the Meta key is the windows key on your qwerty by default)

**Track Height** This entry leads to a sub-menu that lists possible track heights. When the track header is selected, use  the 1- 7 numerical keys to adjust the height.
The sub-menu for track height is:

[[https://github.com/ccherrett/oom/wiki/images/track-header-midi-menu-height.png]]

**Show GUI** This entry does nothing at this moment in time.


<h3>Midi Track Routing</h3>

A midi track is single midi channel, can have multiple inputs, and routes out through a single port, on a single channel.




<h2>Audio Track</h2>


[[https://github.com/ccherrett/oom/wiki/images/track-header-audio-new.png]]

[[https://github.com/ccherrett/oom/wiki/images/track-header-audio-active.png]]

An OOM Audio Track when created is Stereo (default), or Mono. When you first create the track, open the mixer strip for the track in the Orchestra Pit, and click on the channel selector icon, to switch between the two.

**Stereo**

[[https://github.com/ccherrett/oom/wiki/images/track-header-audio-mixer-1.png]]

**Mono**

[[https://github.com/ccherrett/oom/wiki/images/track-header-audio-mixer-2.png]]


An Audio track has a rightclick menu which is as follows:

[[https://github.com/ccherrett/oom/wiki/images/track-audio-menu-1.png]]

The first entry leads to a directory tree with sub-menus for Track Colour selection. See the section **Track and Part Colours** at the bottom of this page for our extensive range of OOM scheme colours.

**Import Audiofile** when selected this action will open a browser, from which you can select an audiofile for import into OOM. The file will be imported to the current playback cursor position in the track.

**Add Track** This entry leads to a sub-menu of track types, where you can add a track to your project.
The sub-menu for Add Track is:

[[https://github.com/ccherrett/oom/wiki/images/track-audio-menu-3.png]]

**Rename Track** This action enables the track name to be changed.

**Delete Track** This action deletes the track.

**Select All Tracks** This action selects all tracks in the current view. The shortcut is **Meta + A** (We assume the Meta key is the windows key on your qwerty by default)

**Track Height** This entry leads to a sub-menu that lists possible track heights. When the track header is selected, use  the 1- 7 numerical keys to adjust the height.
The sub-menu for track height is:

[[https://github.com/ccherrett/oom/wiki/images/track-header-midi-menu-height.png]]





<h3>Audio Track Routing</h3>

An Audio track will accept inputs from Input Busses, and can output to Audio Busses, and Output Busses. Audio Tracks are routed to MASTER by default.

 For more on OOM Audio routing, see the wiki page:

[ **Creating a project/Setting up Audio** ](https://github.com/ccherrett/oom/wiki/Creating-a-project)



<h2>Input Buss</h2>


[[https://github.com/ccherrett/oom/wiki/images/track-header-input-new.png]]

[[https://github.com/ccherrett/oom/wiki/images/track-header-input-active.png]]


An OOM Input Buss when created is Stereo (default), or Mono. When you first create the track, open the mixer strip for the track in the Orchestra Pit, and click on the channel selector icon, to switch between the two.

**Stereo**

[[https://github.com/ccherrett/oom/wiki/images/track-header-mixer-buss-1.png]]

**Mono**

[[https://github.com/ccherrett/oom/wiki/images/track-header-mixer-buss-2.png]]


An Input Buss has a rightclick menu which is as follows:

[[https://github.com/ccherrett/oom/wiki/images/track-header-menu-buss.png]]

The first entry leads to a directory tree with sub-menus for Track Colour selection. See the section **Track and Part Colours** at the bottom of this page for our extensive range of OOM scheme colours.

**Add Track** This entry leads to a sub-menu of track types, where you can add a track to your project.
The sub-menu for Add Track is:

[[https://github.com/ccherrett/oom/wiki/images/track-audio-menu-3.png]]

**Rename Track** This action enables the track name to be changed.

**Delete Track** This action deletes the track.

**Select All Tracks** This action selects all tracks in the current view. The shortcut is **Meta + A** (We assume the Meta key is the windows key on your qwerty by default)

**Track Height** This entry leads to a sub-menu that lists possible track heights. When the track header is selected, use  the 1- 7 numerical keys to adjust the height.
The sub-menu for track height is:

[[https://github.com/ccherrett/oom/wiki/images/track-header-midi-menu-height.png]]


<h3>Input Buss Routing</h3>

An Input Buss can accept external JACK ports as inputs if JACK is running, or external ALSA ports as inputs if ALSA is running, and can route to Audio Tracks, Audio Busses, and Output Busses, including MASTER.

 For more on OOM Audio routing, see the wiki page:

[ **Creating a project/Setting up Audio** ](https://github.com/ccherrett/oom/wiki/Creating-a-project)





<h2>Audio Buss</h2>


[[https://github.com/ccherrett/oom/wiki/images/track-header-buss-new.png]]

[[https://github.com/ccherrett/oom/wiki/images/track-header-buss-active.png]]


An OOM Audio Buss when created is Stereo (default), or Mono. When you first create the track, open the mixer strip for the track in the Orchestra Pit, and click on the channel selector icon, to switch between the two.

**Stereo**

[[https://github.com/ccherrett/oom/wiki/images/track-header-mixer-buss-1.png]]

**Mono**

[[https://github.com/ccherrett/oom/wiki/images/track-header-mixer-buss-2.png]]


An Audio Buss has a rightclick menu which is as follows:

[[https://github.com/ccherrett/oom/wiki/images/track-header-menu-buss.png]]

The first entry leads to a directory tree with sub-menus for Track Colour selection. See the section **Track and Part Colours** at the bottom of this page for our extensive range of OOM scheme colours.


**Add Track** This entry leads to a sub-menu of track types, where you can add a track to your project.
The sub-menu for Add Track is:

[[https://github.com/ccherrett/oom/wiki/images/track-audio-menu-3.png]]

**Rename Track** This action enables the track name to be changed.

**Delete Track** This action deletes the track.

**Select All Tracks** This action selects all tracks in the current view. The shortcut is **Meta + A** (We assume the Meta key is the windows key on your qwerty by default)

**Track Height** This entry leads to a sub-menu that lists possible track heights. When the track header is selected, use  the 1- 7 numerical keys to adjust the height.
The sub-menu for track height is:

[[https://github.com/ccherrett/oom/wiki/images/track-header-midi-menu-height.png]]


<h3>Audio Buss Routing</h3>

An Audio Buss will accept input from Input Busses and Audio Tracks, and can output to Output Busses, including MASTER.


 For more on OOM Audio routing, see the wiki page:

[ **Creating a project/Setting up Audio** ](https://github.com/ccherrett/oom/wiki/Creating-a-project)



<h2>Output Buss</h2>


**Stereo**

[[https://github.com/ccherrett/oom/wiki/images/track-header-audio-mixer-1.png]]

**Mono**

[[https://github.com/ccherrett/oom/wiki/images/track-header-audio-mixer-2.png]]


An Output Buss has a rightclick menu which is as follows:

[[https://github.com/ccherrett/oom/wiki/images/track-header-menu-buss.png]]

The first entry leads to a directory tree with sub-menus for Track Colour selection. See the section **Track and Part Colours** at the bottom of this page for our extensive range of OOM scheme colours.

**Add Track** This entry leads to a sub-menu of track types, where you can add a track to your project.
The sub-menu for Add Track is:

[[https://github.com/ccherrett/oom/wiki/images/track-audio-menu-3.png]]

**Rename Track** This action enables the track name to be changed.

**Delete Track** This action deletes the track.

**Select All Tracks** This action selects all tracks in the current view. The shortcut is **Meta + A** (We assume the Meta key is the windows key on your qwerty by default)

**Track Height** This entry leads to a sub-menu that lists possible track heights. When the track header is selected, use  the 1- 7 numerical keys to adjust the height.
The sub-menu for track height is:

[[https://github.com/ccherrett/oom/wiki/images/track-header-midi-menu-height.png]]


<h3>Output Buss Routing</h3>

An Output Buss can accept input from Input Busses, Audio Tracks, and Audio Busses, and can output to external JACK ports if JACK is running, and external ALSA ports if ALSA is running.

 For more on OOM Audio routing, see the wiki page:

[ **Creating a project/Setting up Audio** ](https://github.com/ccherrett/oom/wiki/Creating-a-project)



<h2>MASTER Buss</h2>


**Stereo**

[[https://github.com/ccherrett/oom/wiki/images/track-header-audio-mixer-1.png]]

**Mono**

[[https://github.com/ccherrett/oom/wiki/images/track-header-audio-mixer-2.png]]


Although the MASTER Buss is actually an Output Buss, we've treated it a little differently, and given it some conditions. 

* It's fixed in a project, and cannot be removed or deleted.
* It appears at the top of the main view in the Composer by default, and cannot be moved.
* The associated mixer strip, in both the MixerDock, and the Mixer, is always visible.

The MASTER Buss has a rightclick menu which is as follows:

[[https://github.com/ccherrett/oom/wiki/images/track-header-menu-output.png]]

The first entry leads to a directory tree with sub-menus for Track Colour selection. See the section **Track and Part Colours** at the bottom of this page for our extensive range of OOM scheme colours.

**Add Track** This entry leads to a sub-menu of track types, where you can add a track to your project.
The sub-menu for Add Track is:

[[https://github.com/ccherrett/oom/wiki/images/track-audio-menu-3.png]]

**Select All Tracks** This action selects all tracks in the current view. The shortcut is **Meta + A** (We assume the Meta key is the windows key on your qwerty by default)

**Track Height** This entry leads to a sub-menu that lists possible track heights. When the track header is selected, use  the 1- 7 numerical keys to adjust the height.
The sub-menu for track height is:

[[https://github.com/ccherrett/oom/wiki/images/track-header-midi-menu-height.png]]


<h3>MASTER Buss Routing</h3>

The MASTER Buss can accept input from Input Busses, Audio Tracks, and Audio Busses, and can output to external JACK ports if JACK is running, and external ALSA ports if ALSA is running.


 For more on OOM Audio routing, see the wiki page:

[ **Creating a project/Setting up Audio** ](https://github.com/ccherrett/oom/wiki/Creating-a-project)



<h2>Aux Buss</h2>


[[https://github.com/ccherrett/oom/wiki/images/track-header-aux-new.png]]

[[https://github.com/ccherrett/oom/wiki/images/track-header-aux-active.png]]


An OOM Aux Buss when created is Stereo (default), or Mono. When you first create the AUX track, open the mixer strip for the track in the Orchestra Pit, and click on the channel selector icon, to switch between the two.


**Stereo**

[[https://github.com/ccherrett/oom/wiki/images/track-header-mixer-buss-1.png]]

**Mono**

[[https://github.com/ccherrett/oom/wiki/images/track-header-mixer-buss-2.png]]


An Aux Buss has a rightclick menu which is as follows:

[[https://github.com/ccherrett/oom/wiki/images/track-header-menu-buss.png]]

The first entry leads to a directory tree with sub-menus for Track Colour selection. See the section **Track and Part Colours** at the bottom of this page for our extensive range of OOM scheme colours.

**Add Track** This entry leads to a sub-menu of track types, where you can add a track to your project.
The sub-menu for Add Track is:

[[https://github.com/ccherrett/oom/wiki/images/track-audio-menu-3.png]]

**Rename Track** This action enables the track name to be changed.

**Delete Track** This action deletes the track.

**Select All Tracks** This action selects all tracks in the current view. The shortcut is **Meta + A** (We assume the Meta key is the windows key on your qwerty by default)

**Track Height** This entry leads to a sub-menu that lists possible track heights. When the track header is selected, use  the 1- 7 numerical keys to adjust the height.
The sub-menu for track height is:

[[https://github.com/ccherrett/oom/wiki/images/track-header-midi-menu-height.png]]

<h3>Aux Buss Routing</h3>

An Aux Buss accepts no inputs, and can route to Output Busses, including the MASTER.


Note that although the Aux buss accepts no routing from other busses, in the conventional sense, when an Aux Buss is created, an Aux "Send" is created in every OOM Audio Track Type, with the exception of Output Busses, and the MASTER. The sends are all routed to the Aux Buss.

You can create as many Aux Busses as you want, and a corresponding send will be created in Audio Track Types, so each Audio Buss, for example, could have 5 or 10 aux sends in it, if that's what you want.


<h2>Midi Track Mixer Strip</h2>

The Midi Track Mixer Strip controls are as follows:

[[https://github.com/ccherrett/oom/wiki/images/mixer-strip-midi-short-1.png|float]]

**Name** At the top of the strip is the name.

**Gain** On the left of the strip is the gain slider. Below that is the slider DB value, which is an editable textbox.

**VU** In the middle of the strip is the VU meter. 

Next to the VU is the vertical Strip functions toolbar. From the top down, the icons represent:

 * **double arrow icon** This icon opens and closes the strip
 * **I** This is the midi input icon, and when selected, opens the connections manager.
 * **Power** The next icon turns the strip on and off.
 * **Red** The red button shows the track is record armed. This is a toggle, and can be clicked on and off. (Shortcut **R** )
 * **Yellow** The Yellow button is Mute.  This is a toggle, and can be clicked on and off. (Shortcut **M** )
 * **Green** The Green button is Solo. This is a toggle, and can be clicked on and off. (Shortcut **S** )

Below the functions toolbar is the Pan knob, and to the left of that is the pan textbox, which is editable.

<br /><br /><br /><br />


[[https://github.com/ccherrett/oom/wiki/images/mixer-strip-midi-short-2.png|float]]

The midi Aux tab contains simple controls for:

 * **Variation** A generic control for modulation.
 * **Reverb** A generic control for Reverb.
 * **Chorus** A generic control for Churs.

<br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br />


<h2>Audio Track Mixer Strip</h2>

The Audio Track Mixer Strip controls are as follows:


[[https://github.com/ccherrett/oom/wiki/images/mixer-strip-audio-short-1.png|float]]

**Name** At the top of the strip is the name.

**Gain** On the left of the strip is the gain slider. Below that is the slider DB value, which is an editable textbox.

**VU** In the middle of the strip is the VU meter. 

Next to the VU is the vertical Strip functions toolbar. From the top down, the icons represent:

 * **double arrow icon** This icon opens and closes the strip
 * **Interlocking rings** This icon is a toggle to switch between Stereo (2 rings) and Mono. (1 ring)
 * **I and O** These icons, representing Input and Output, open the connections manager.
 * **Power** The next icon turns the strip on and off.
 * **Red** The red button shows the track is record armed. This is a toggle, and can be clicked on and off. (Shortcut **R** )
 * **Yellow** The Yellow button is Mute.  This is a toggle, and can be clicked on and off. (Shortcut **M** )
 * **Green** The Green button is Solo. This is a toggle, and can be clicked on and off. (Shortcut **S** )

Below the functions toolbar is the Pan knob, and to the left of that is the pan textbox, which is editable.
At the bottom of the strip is the word **Off**. This is your Automation state menu, and clicking on it will open the menu, from which you can choose **Off**, **Read**, **Touch**, and **Write**.

[[https://github.com/ccherrett/oom/wiki/images/mixer-strip-open-audio.gif|float]]

This gif shows the audio mixer strip in an open state. There are 2 tabs **Aux**, and **FX**. 

 * **AUX** You can add as many Auxes as you want in OOM,  and each one will show up in all Audio track types. Next to each Aux knob is a presend checkbox. When the box is checked then the Aux send behaves as a pre-send. When the box is checked off, then your main audio signal for the strip will go through the Aux, and any gain changes you make in the strip will affect the Aux send as well.
 * **FX** The FX tab is where you add plugins to the strip. There are 1024 plugin slots, so you should have enough for all but the most adventurous of projects. LV2 Effects, Ladspa, and DSSI are the plugin formats supported, and when you rightclick an entry in the FX list, a new menu will popup, giving you options to choose from. For a more detailed explanation of OOM and plugins, please visit the wiki page:


[ **Plugins** ](https://github.com/ccherrett/oom/wiki/Plugins)
<br /><br />

[[https://github.com/ccherrett/oom/wiki/images/audio-buss-style.gif|float]]

The 4 colour styles you can choose from for the mixer strip are:

 * Track
 * Gradient
 * Blue
 * Grey

Note that style changes for mixer strips are global.
<br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br />



<h2>Input Buss Mixer Strip</h2>


The Input Buss Mixer Strip controls are as follows:

[[https://github.com/ccherrett/oom/wiki/images/mixer-strip-input-short-1.png|float]]

**Name** At the top of the strip is the name.

**Gain** On the left of the strip is the gain slider. Below that is the slider DB value, which is an editable textbox.

**VU** In the middle of the strip is the VU meter. 

Next to the VU is the vertical Strip functions toolbar. From the top down, the icons represent:

 * **double arrow icon** This icon opens and closes the strip
 * **Interlocking rings** This icon is a toggle to switch between Stereo (2 rings) and Mono. (1 ring)
 * **I and O** These icons, representing Input and Output, open the connections manager.
 * **Power** The next icon turns the strip on and off.
 * **Yellow** The Yellow button is Mute.  This is a toggle, and can be clicked on and off. (Shortcut **M** )
 * **Green** The Green button is Solo. This is a toggle, and can be clicked on and off. (Shortcut **S** )

Below the functions toolbar is the Pan knob, and to the left of that is the pan textbox, which is editable.
At the bottom of the strip is the word **Off**. This is your Automation state menu, and clicking on it will open the menu, from which you can choose **Off**, **Read**, **Touch**, and **Write**.

[[https://github.com/ccherrett/oom/wiki/images/mixer-strip-open-input.gif|float]]

 * **AUX** You can add as many Auxes as you want in OOM,  and each one will show up in all Audio track types. Next to each Aux knob is a presend checkbox. When the box is checked then the Aux send behaves as a pre-send. When the box is checked off, then your main audio signal for the strip will go through the Aux, and any gain changes you make in the strip will affect the Aux send as well.
 * **FX** The FX tab is where you add plugins to the strip. There are 1024 plugin slots, so you should have enough for all but the most adventurous of projects. LV2 Effects, Ladspa, and DSSI are the plugin formats supported, and when you rightclick an entry in the FX list, a new menu will popup, giving you options to choose from. For a more detailed explanation of OOM and plugins, please visit the wiki page:


[ **Plugins** ](https://github.com/ccherrett/oom/wiki/Plugins)

<br /><br /><br /><br /><br /><br /><br />

[[https://github.com/ccherrett/oom/wiki/images/input-buss-style.gif|float]]

The 4 colour styles you can choose from for the mixer strip are:

 * Track
 * Gradient
 * Blue
 * Grey

Note that style changes for mixer strips are global.
<br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br />


<h2>Audio Buss Mixer Strip</h2>


The Audio Buss Mixer Strip controls are as follows:


[[https://github.com/ccherrett/oom/wiki/images/mixer-strip-buss-short-1.png|float]]

**Name** At the top of the strip is the name.

**Gain** On the left of the strip is the gain slider. Below that is the slider DB value, which is an editable textbox.

**VU** In the middle of the strip is the VU meter. 

Next to the VU is the vertical Strip functions toolbar. From the top down, the icons represent:

 * **double arrow icon** This icon opens and closes the strip
 * **Interlocking rings** This icon is a toggle to switch between Stereo (2 rings) and Mono. (1 ring)
 * **I and O** These icons, representing Input and Output, open the connections manager.
 * **Power** The next icon turns the strip on and off.
 * **Yellow** The Yellow button is Mute.  This is a toggle, and can be clicked on and off. (Shortcut **M** )
 * **Green** The Green button is Solo. This is a toggle, and can be clicked on and off. (Shortcut **S** )

Below the functions toolbar is the Pan knob, and to the left of that is the pan textbox, which is editable.
At the bottom of the strip is the word **Off**. This is your Automation state menu, and clicking on it will open the menu, from which you can choose **Off**, **Read**, **Touch**, and **Write**.

[[https://github.com/ccherrett/oom/wiki/images/mixer-strip-open-buss.gif|float]]

 * **AUX** You can add as many Auxes as you want in OOM,  and each one will show up in all Audio track types. Next to each Aux knob is a presend checkbox. When the box is checked then the Aux send behaves as a pre-send. When the box is checked off, then your main audio signal for the strip will go through the Aux, and any gain changes you make in the strip will affect the Aux send as well.
 * **FX** The FX tab is where you add plugins to the strip. There are 1024 plugin slots, so you should have enough for all but the most adventurous of projects. LV2 Effects, Ladspa, and DSSI are the plugin formats supported, and when you rightclick an entry in the FX list, a new menu will popup, giving you options to choose from. For a more detailed explanation of OOM and plugins, please visit the wiki page:


[ **Plugins** ](https://github.com/ccherrett/oom/wiki/Plugins)


<br /><br /><br /><br /><br /><br />


[[https://github.com/ccherrett/oom/wiki/images/buss-buss-style.gif|float]]

The 4 colour styles you can choose from for the mixer strip are:

 * Track
 * Gradient
 * Blue
 * Grey

Note that style changes for mixer strips are global.
<br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br />




<h2>Output Buss Mixer Strip</h2>


The Output Buss Mixer Strip controls are as follows:


[[https://github.com/ccherrett/oom/wiki/images/mixer-strip-output-short-1.png|float]]


**Name** At the top of the strip is the name.

**Gain** On the left of the strip is the gain slider. Below that is the slider DB value, which is an editable textbox.

**VU** In the middle of the strip is the VU meter. 

Next to the VU is the vertical Strip functions toolbar. From the top down, the icons represent:

 * **double arrow icon** This icon opens and closes the strip
 * **Interlocking rings** This icon is a toggle to switch between Stereo (2 rings) and Mono. (1 ring)
 * **I and O** These icons, representing Input and Output, open the connections manager.
 * **Power** The next icon turns the strip on and off.
 * **Red** The red button shows the track is record armed. This is a toggle, and can be clicked on and off. (Shortcut **R** )
 * **Yellow** The Yellow button is Mute.  This is a toggle, and can be clicked on and off. (Shortcut **M** )
 * **Green** The Green button is Solo. This is a toggle, and can be clicked on and off. (Shortcut **S** )

Below the functions toolbar is the Pan knob, and to the left of that is the pan textbox, which is editable.
At the bottom of the strip is the word **Off**. This is your Automation state menu, and clicking on it will open the menu, from which you can choose **Off**, **Read**, **Touch**, and **Write**.

[[https://github.com/ccherrett/oom/wiki/images/mixer-strip-output-short-fx.png|float]]

 * **FX** The FX tab is where you add plugins to the strip. There are 1024 plugin slots, so you should have enough for all but the most adventurous of projects. LV2 Effects, Ladspa, and DSSI are the plugin formats supported, and when you rightclick an entry in the FX list, a new menu will popup, giving you options to choose from. For a more detailed explanation of OOM and plugins, please visit the wiki page:


[ **Plugins** ](https://github.com/ccherrett/oom/wiki/Plugins)


<br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br />



[[https://github.com/ccherrett/oom/wiki/images/output-buss-style.gif|float]]

The 4 colour styles you can choose from for the mixer strip are:

  * Track
  * Gradient
  * Blue
  * Grey

Note that style changes for mixer strips are global.
<br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br />


<h2>MASTER Buss Mixer Strip</h2>

The MASTER Buss Mixer Strip is effectively an Output Buss. In OOM, the MASTER is always in view in the Mixer, Mixerdock, and the associated track header in the Composer. It doesn't work within our View Engine, and cannot be hidden from view.


The MASTER Buss Mixer Strip controls are as follows:


[[https://github.com/ccherrett/oom/wiki/images/mixer-strip-master-short-1.png|float]]


**Name** At the top of the strip is the name.

**Gain** On the left of the strip is the gain slider. Below that is the slider DB value, which is an editable textbox.

**VU** In the middle of the strip is the VU meter. 

Next to the VU is the vertical Strip functions toolbar. From the top down, the icons represent:

  * **double arrow icon** This icon opens and closes the strip
  * **Interlocking rings** This icon is a toggle to switch between Stereo (2 rings) and Mono. (1 ring)
  * **I and O** These icons, representing Input and Output, open the connections manager.
  * **Power** The next icon turns the strip on and off.
  * **Red** The red button shows the track is record armed. This is a toggle, and can be clicked on and off. (Shortcut **R** )
  * **Yellow** The Yellow button is Mute.  This is a toggle, and can be clicked on and off. (Shortcut **M** )
  * **Green** The Green button is Solo. This is a toggle, and can be clicked on and off. (Shortcut **S** )

Below the functions toolbar is the Pan knob, and to the left of that is the pan textbox, which is editable.
At the bottom of the strip is the word **Off**. This is your Automation state menu, and clicking on it will open the menu, from which you can choose **Off**, **Read**, **Touch**, and **Write**.

[[https://github.com/ccherrett/oom/wiki/images/mixer-strip-master-short-fx.png|float]]

 * **FX** The FX tab is where you add plugins to the strip. There are 1024 plugin slots, so you should have enough for all but the most adventurous of projects. LV2 Effects, Ladspa, and DSSI are the plugin formats supported, and when you rightclick an entry in the FX list, a new menu will popup, giving you options to choose from. For a more detailed explanation of OOM and plugins, please visit the wiki page:


[ **Plugins** ](https://github.com/ccherrett/oom/wiki/Plugins)

<br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br />



[[https://github.com/ccherrett/oom/wiki/images/master-buss-style.gif|float]]

The 4 colour styles you can choose from for the mixer strip are:

 * Track
 * Gradient
 * Blue
 * Grey

Note that style changes for mixer strips are global.
<br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br />


<h2>Aux Buss Mixer Strip</h2>


The Aux Buss Mixer Strip controls are as follows:


[[https://github.com/ccherrett/oom/wiki/images/mixer-strip-aux-short-1.png|float]]


**Name** At the top of the strip is the name.

**Gain** On the left of the strip is the gain slider. Below that is the slider DB value, which is an editable textbox.

**VU** In the middle of the strip is the VU meter. 

Next to the VU is the vertical Strip functions toolbar. From the top down, the icons represent:

 * **double arrow icon** This icon opens and closes the strip
 * **Interlocking rings** This icon is a toggle to switch between Stereo (2 rings) and Mono. (1 ring)
 * **O** This icon is output, and when clicked opens the connections manager.
 * **Power** The next icon turns the strip on and off.
 * **Yellow** The Yellow button is Mute.  This is a toggle, and can be clicked on and off. (Shortcut **M** )
 * **Green** The Green button is Solo. This is a toggle, and can be clicked on and off. (Shortcut **S** )

Below the functions toolbar is the Pan knob, and to the left of that is the pan textbox, which is editable.
At the bottom of the strip is the word **Off**. This is your Automation state menu, and clicking on it will open the menu, from which you can choose **Off**, **Read**, **Touch**, and **Write**.


[[https://github.com/ccherrett/oom/wiki/images/mixer-strip-aux-short-fx.png|float]]

 * **FX** The FX tab is where you add plugins to the strip. There are 1024 plugin slots, so you should have enough for all but the most adventurous of projects. LV2 Effects, Ladspa, and DSSI are the plugin formats supported, and when you rightclick an entry in the FX list, a new menu will popup, giving you options to choose from. For a more detailed explanation of OOM and plugins, please visit the wiki page:


[ **Plugins** ](https://github.com/ccherrett/oom/wiki/Plugins)


<br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br />


[[https://github.com/ccherrett/oom/wiki/images/aux-buss-style.gif|float]]

The 4 colour styles you can choose from for the mixer strip are:

 * Track
 * Gradient
 * Blue
 * Grey

Note that style changes for mixer strips are global.

<br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br /><br />




<h2>Track and Part Colours</h2>
  
OOM has a defined Track and Part colour scheme, with a considerable selection, so we're fairly confident that users will find something to their particular taste.

Importantly, this variety enables the user, through colour recognition, to create templates and projects that visual work for them.

Selected colours can be used per track and per part. The user may create a default for a particular track in a template, but in a project may decide to change some part colours in a track to emphasize a particular phrase, or indicate a Verse, or Chorus. The choice is yours.

Here's the right click menu selections for colours in OOM, and their names. We've put these in themed directories, and hope we've come up with unforgettable names, that users will be quick to identify as preferred, or favourites.

**Splash**

[[https://github.com/ccherrett/oom/wiki/images/colour-menu-splash.png]]

**Frostings**

[[https://github.com/ccherrett/oom/wiki/images/colour-menu-frostings.png]]

**Day Off**

[[https://github.com/ccherrett/oom/wiki/images/colour-menu-dayoff.png]]

**Drinks**

[[https://github.com/ccherrett/oom/wiki/images/colour-menu-drinks.png]]

**Designer**

[[https://github.com/ccherrett/oom/wiki/images/colour-menu-designer.png]]

**Glow Sticks**

[[https://github.com/ccherrett/oom/wiki/images/colour-menu-glowsticks.png]]

**Spring**

[[https://github.com/ccherrett/oom/wiki/images/colour-menu-spring.png]]

**Summer**

[[https://github.com/ccherrett/oom/wiki/images/colour-menu-summer.png]]

**Autumn**

[[https://github.com/ccherrett/oom/wiki/images/colour-menu-autumn.png]]

**Winter**

[[https://github.com/ccherrett/oom/wiki/images/colour-menu-winter.png]]

**Naturals**

[[https://github.com/ccherrett/oom/wiki/images/colour-menu-naturals.png]]

**OOM Colours**

[[https://github.com/ccherrett/oom/wiki/images/colour-menu-oom.png]]

