*We'll update this FAQ as questions come up from users, but we ask if it's to do with the operation of OOM, please refer to the wiki Manual pages.*

For an index of pages, and the sections in each page, please go to:

[ **Getting Started** ](https://github.com/ccherrett/oom/wiki/Getting-Started)

_______________________________________________


**-- checking for module 'jack>=1.95' -- package 'jack>=1.95' not found**

This messages comes up in our Cmake file, as a check for jack2. We're aware of this, but it won't affect your install. It's on our list.

________________________________________________


**Help, i can't get sound!**

Install the SSO sample lib following the instructions here:

[ **Installing OOM** ](https://github.com/ccherrett/oom/wiki/Installing-OOM)

We've tested this setup extensively, and know it works. You'll not only get a default modestly sized Orchestral Set to get you going, but follow the instructions, and you'll have a working template to begin with.

________________________________________________

**How can i reopen the Orchestra Pit and other docks, if i've closed them?**

Rightclick in a blank area in OOM, and a menu will come up, with show/hide state of the docks. Select the one you want.


_________________________________________________

**Why don't you do Synths in OOM?**

We use Linuxsampler as part of our project pipeline, and any additional synths, like Yoshimi for instance, are run externally. 

We are considering adding support for LV2 based synths in the future, like the calf organ, but there's no time set when this may or may not happen.
__________________________________________________

**What's the deal with plugins?**

We support LV2 effects plugins, and Ladpsa effects.

For more information about using plugins in OOM, go to:

https://github.com/ccherrett/oom/wiki/Plugins

____________________________________________________

**I've got everything opened fine as a brand new project, but the playback cursor doesn't seem to want to move!**

By default, OOM is set with a 1 bar duration for any new project, with no as yet recorded midi or audio.

To set an initial value for your project that is greater than one bar, rightclick in a blank area of OOM, and open the entry **The Composer Settings**. On the left of this toolbar, you'll see a value box for number of bars. Click in it, and type your new numerical preference.

______________________________________________________

