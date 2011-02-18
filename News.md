Welcome to our News page.

It's here that we'll add occasional updates for users as to where we are, and what we're working on, as well as snippets of news we feel would benefit our users, in the quest to have a great setup.

__________________________________________________

Had a test this week of Gabriel Benningfield's Composite LV2 plugin, and it went pretty well. For those users who struggle sometimes with the timing in Hydrogen, Gabriel has used the backend, added jackmidi (woohoo), and built the LV2. 

I tested using both Zynjacku, and lv2_jack_host, as hosts for the plugin, and both performed ok, with no dropouts or segfaults.
Composite reads Hydrogen drumkits, and the user can add them to a preset file, giving each a patch number in turn.
When used with lv2_jack_host, the plugin is loaded in a terminal, and will by default load the first drumkit, which in our case, was the GM drumkit (patch 0).
From OOM2, I created a "composite" jackmidi port, and directed the outs to composite/lv2_jack_host, then ran the plugin audio back into OOM2.
Then I created a midi drum track, and set composite as the midi out port.

It all just worked, and from the track input, my midi keyboard, i was able to "play" the kit just fine, with good timing, during recording and playback. 

Had a great time with Composite, and it ran all day without complaint, or crash. This is definitely one to keep, and i'll be watching Gabriel's site for updates, and news. 

For more about Composite, and Gabriel's Tritium engine project, go to:

http://gabe.is-a-geek.org/composite/

Thanks Gabriel, nice work.

