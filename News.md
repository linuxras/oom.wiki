[[Home]]

Welcome to our News page.

It's here that we'll add occasional updates for users as to where we are, and what we're working on, as well as snippets of news we feel would benefit our users, in the quest to have a great setup.

<h2>It is here!</h2>

OpenOctaveMidi 2011 is released into the wild!

Our 64 and 32bit Midi and Audio sequencer has enjoyed a big update, a facelift, and lots of bugs have been squashed. From our Patch Sequencer to our professional standard Performer pianoroll midi editor, OpenOctaveMidi has matured into a professional standard DAW for creating music, whether it's a small ensemble, or a full film score. We've removed as much of the admin as possible, to give you far more creative time.

Some of our latest features include:

* Updated Patch Sequencer
* New Keyswitch Engine for allocating patches to keyswitches. You can now bring your favourite patches together in one efficient workflow.
* Our new Midi Assign engine, a truly generic surface engine, in which users can build specific CC assignments for control surfaces.
* Our brand new Tracklist feature in the Performer, that takes multiple part input, edit and remove in the Performer to a new level. You can now open the Performer and work in it completely, with either live record or step input, create and delete parts, Epic recording, and more. The Tracklist puts the professional Midi Composer in one window, for project creation from start to finish.
* Completely new colour scheme for easy track and part recognition. Choose from over 100 professionally designed colours matches that provide unique visual cues in the Composer canvas, no matter how busy the project. We've named the colours making them easy to identify, and remember.
* Redesigned Track headers, with 3 project management buttons, a sleek and slimline design, and full width track header naming. No more hard to understand abbreviations!
* Consolidation of popup and menu dialogs into the Orchestra Pit, keeping the important functions under your finger tips, and the occasional use functions out of the way, but within easy reach.
* Midi and Audio engine improvements for greater stability.
* Extensively redesigned Automation features, including easy to grab nodes, instant node creation and removal, and Copy/Paste Automation sections to another part or section of another track.
* New Fade in and Out design, with sample accurate transition, and subtly shaded faded areas to quickly see how much fade is applied without interfering with your canvas overview.
* Our new Mixerdock, which instantly provides a mixer strip view of your tracks in the Composer, makes checking levels for current Views a workflow delight.
* Epic Views, our new engine that makes simultaneous transposed on pass recording a reality, brings massive time saving workflow to you. No more recording the same line in several tracks one at a time. Create an Epic views, hit Record, and play. Easy.
* Our new Main Mixer, with multiple row selection, mixer strip expand and contract either individually, or globally, 1024 plugin slots, and more.
* LV2 effect plugin support, and a completely new plugin manager with intelligent filtered search functions.
* Import midimaps directly from Linuxsampler with our unique Import Instrument feature. No more building your large sample library banks and patches twice. Do it once iun Linuxsampler, and Import instruments creates a matching Instrument Set. A massive time saver.
* And many more tweaks, design changes, and workflow enhancements.....!

OpenOctaveMidi, brought to you by the OpenOctaveProject team, dedicated to creating and using the best workflow pipeline for professional and new user alike.



__________________________________________________

Had a test this week of Gabriel Benningfield's Composite LV2 plugin, and it went pretty well. For those users who struggle sometimes with the timing in Hydrogen, Gabriel has used the backend, added jackmidi (woohoo), and built the LV2. 

I tested using both Zynjacku, and lv2_jack_host, as hosts for the plugin, and both performed ok, with no dropouts or segfaults.
Composite reads Hydrogen drumkits, and the user can add them to a preset file, giving each a patch number in turn.
When used with lv2_jack_host, the plugin is loaded in a terminal, and will by default load the first drumkit, which in our case, was the GM drumkit (patch 0).
From OOM, I created a "composite" jackmidi port, and directed the outs to composite/lv2_jack_host, then ran the plugin audio back into OOM.
Then I created a midi drum track, and set composite as the midi out port.

It all just worked, and from the track input, my midi keyboard, i was able to "play" the kit just fine, with good timing, during recording and playback. Using OOM's Performer, i was able to "draw" some nifty drum sequences, using Composite as the Drum Engine, so for those who want or need Drums, and don't have a gig file to do the same in Linuxsampler, then Composite may be a good alternative for you.

Had a great time with Composite, and it ran all day without complaint, or crash. This is definitely one to keep, and i'll be watching Gabriel's site for updates, and news. 

For more about Composite, and Gabriel's Tritium engine project, go to:

[Composite](http://gabe.is-a-geek.org/composite/)

Thanks Gabriel, nice work.


_____________________________________________________________________

For our Gentoo users, we now have our own overlay, which can be installed with layman, called oomidi.

Our newest team member Goran Mekic organised this in a very short time indeed.

Thanks Goran!

_____________________________________________________________________


04.09.2011

OOM marches on, and the work behind the scenes continues. Rumour has it declassification will occur somewhere near October the 1st........





05.07.2011

A quick update for users that we're working hard in the background, finetuning OOM, to improve the stability, and daily useability of OOM.

29.01.2011

We've been updating steadily, but we'd like to mention one in particular.

Nedko Arnaudov has supplied a patch to enable Ladish Level 1 in OOM2.

Many Thanks Nedko.

for more information about the LADI session handler, pay a visit to:
<br />
[Ladish](http://ladish.org/)
<br />



[[Home]]