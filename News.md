[[Home]]

Welcome to our News page.

It's here that we'll add occasional updates for users as to where we are, and what we're working on, as well as snippets of news we feel would benefit our users, in the quest to have a great setup.

__________________________________________________

Had a test this week of Gabriel Benningfield's Composite LV2 plugin, and it went pretty well. For those users who struggle sometimes with the timing in Hydrogen, Gabriel has used the backend, added jackmidi (woohoo), and built the LV2. 

I tested using both Zynjacku, and lv2_jack_host, as hosts for the plugin, and both performed ok, with no dropouts or segfaults.
Composite reads Hydrogen drumkits, and the user can add them to a preset file, giving each a patch number in turn.
When used with lv2_jack_host, the plugin is loaded in a terminal, and will by default load the first drumkit, which in our case, was the GM drumkit (patch 0).
From OOM2, I created a "composite" jackmidi port, and directed the outs to composite/lv2_jack_host, then ran the plugin audio back into OOM2.
Then I created a midi drum track, and set composite as the midi out port.

It all just worked, and from the track input, my midi keyboard, i was able to "play" the kit just fine, with good timing, during recording and playback. Using OOM2's Drum editor, i was able to "draw" some nifty drum sequences, using Composite as the Drum Engine, so for those who want or need Drums, and don;t have a gig file to do the same in Linuxsampler, then Composite may be a good alternative for you.

Had a great time with Composite, and it ran all day without complaint, or crash. This is definitely one to keep, and i'll be watching Gabriel's site for updates, and news. 

For more about Composite, and Gabriel's Tritium engine project, go to:

[Composite](http://gabe.is-a-geek.org/composite/)

Thanks Gabriel, nice work.
_____________________________________________________________________

And while we're on Drums, check out the SimpleDrums internal synth in OOM2, called simplesynth in your new synth track menu. We've had quite a bit of fun with it, and so have some of our users, as they've reported. SimpleDrums takes wavs in 16 slots and has lots of controls to tweak, so there's plenty of room to express yourself!

_____________________________________________________________________

For our Gentoo users, we now have our own overlay, which can be installed with layman, called oomidi.

Our newest team member Goran Mekic organised this in a very short time indeed.

Thanks Goran!

_____________________________________________________________________


[[Home]]