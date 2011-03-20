[Home](https://github.com/ccherrett/oom/wiki)  [QuickStart Manual](https://github.com/ccherrett/oom/wiki/Quick-Start-Manual)   [GettingStarted](https://github.com/ccherrett/oom/wiki/GettingStarted)  [Arranger Window](https://github.com/ccherrett/oom/wiki/Arranger-window)    [Pianoroll Editor](https://github.com/ccherrett/oom/wiki/PianoRoll-Editor) Drum Editor [Mixer Window](https://github.com/ccherrett/oom/wiki/Mixer-Window)  [TrackView](https://github.com/ccherrett/oom/wiki/TrackView)  [Tracks](https://github.com/ccherrett/oom/wiki/Tracks)   [Patch Sequencer](https://github.com/ccherrett/oom/wiki/Patch-Sequencer)   [Windows](https://github.com/ccherrett/oom/wiki/Windows)  [Instrument Sets](https://github.com/ccherrett/oom/wiki/Instrument-Sets)  [Shortcuts](https://github.com/ccherrett/oom/wiki/Shortcuts)  [Automation](https://github.com/ccherrett/oom/wiki/Automation)

[Creating a project](https://github.com/ccherrett/oom/wiki/Creating-a-project)
<br />
**The Drum Editor**

The Drum Editor in its basic form is a slightly different form of the PianoRoll Editor, specifically for Percussion.
Unlike it's cousin, the PR, the insertion of events is by drum type in a GM percussion map, and the events are diamond shaped in appearance, represented as "hits". In OOM2, the Drum editor is opened to edit drum parts, from a special midi drum track.
<br />
<br />

**The Drum Editor**
<br />
[[https://github.com/ccherrett/oom/wiki/images/drumview.png|float]]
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

In this complete picture of the Drum Editor, is 3 distinct sections. At the top is the menu and tools section, with the requirements for administering the drum part, adding specialised plugins, and other editing options.

[[https://github.com/ccherrett/oom/wiki/images/drumview1.png|float]]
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
In the toolbar and menu section we see standard menus and the following tools:

The menu bar across the top.

[[https://github.com/ccherrett/oom/wiki/images/drumview2.png|float]]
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
In the main drum canvas....
<br />
[[https://github.com/ccherrett/oom/wiki/images/drumview3.png]]
<br />
<br />
<br />
<br />
<br />
And the Drum Editor controller lanes. In the Drum Editor, velocity events are shown for each instrument, when the corresponding header name is selected.
<br />
<br />
<br />
<br />
<br />
The OOM2 Drum editor has an additional feature, and that's the ability to create your own drum maps. This could be used, for example, to build a map corresponding with a drumkit used by Hydrogen, or it's LV2 plugin jackmidi-enabled offshoot, [Composite](http://gabe.is-a-geek.org/composite/). With Composite, you can load the LV2 in a host, like lv2_jack_host, or Zynjacku. Follow the instructions for creating a preset file, and in that preset, list all your Hydrogen drumkits, giving each one a patch number. When Composite is started, after OOM2, and you've made the neccessary connections, you can enable a drumkit of your choice with the designated patch number, and that kit will load, enabling you to "play" the kit, using your midi keyboard into a Drum Midi track in OOM2. (Don't forget to arm the track, or you won't hear anything.) If you want to write your drum midi line manually, then add an empty part, and open the drum editor. ( **Shortcut is Control + D** )
<br />
To create your own drummaps, load the GM map first, then simply adjust the patch names to your requirements by double clicking on them. It's important to remember that the port represented for each name is the out port, and you'll need to adjust that too, so it corresponds with the port you've built to route midi out to composite, or another drum sampler you might be using. You can the see the port and other information for the patchname by sliding the main canvas to the right. Each patch port must be adjusted individually, as some users may be sending midi data to more than one sampler or device.

<br />
[Home](https://github.com/ccherrett/oom/wiki)   [QuickStart Manual](https://github.com/ccherrett/oom/wiki/Quick-Start-Manual)   [GettingStarted](https://github.com/ccherrett/oom/wiki/GettingStarted)  [Arranger Window](https://github.com/ccherrett/oom/wiki/Arranger-window)    [Pianoroll Editor](https://github.com/ccherrett/oom/wiki/PianoRoll-Editor)  Drum Editor  [Mixer Window](https://github.com/ccherrett/oom/wiki/Mixer-Window)  [TrackView](https://github.com/ccherrett/oom/wiki/TrackView)  [Tracks](https://github.com/ccherrett/oom/wiki/Tracks)   [Patch Sequencer](https://github.com/ccherrett/oom/wiki/Patch-Sequencer)   [Windows](https://github.com/ccherrett/oom/wiki/Windows)  [Instrument Sets](https://github.com/ccherrett/oom/wiki/Instrument-Sets)  [Shortcuts](https://github.com/ccherrett/oom/wiki/Shortcuts)   [Automation](https://github.com/ccherrett/oom/wiki/Automation)

[Creating a project](https://github.com/ccherrett/oom/wiki/Creating-a-project)