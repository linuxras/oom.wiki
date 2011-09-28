Yoshimi is a linux only based synth as an offshoot of the more widely known multi-arch Zynaddsubfx. Yoshimi operates as a standalone app, and can be easily ported in and out of OOM, in much the same way as Linuxsampler. Late versions of Yoshimi respond to bank and patch messages from OOM, and there is a wealth of preset bank and patches that come with Yoshimi that can be triggered to load, and sound, in your OOM project.


This page is a brief description of how Yoshimi can be used with OOM, to potentially provide extra interesting effects for film-score, atmospheric soundscapes, and so on.

Yoshimi, like many standalone synths, is driven by midi, in this case jackmidi, and is structured to run as one midi port, with 16 channels to choose from, each of which can be loaded with a different instrument patch.


**Main Window**

**Controller edit dialog**

**Banks and Patches**

**Yoshimi Mixer**

**Yoshimi and OOM midi**

**Yoshimi and OOM Audio**

<h2>Main Window</h2>


[[https://github.com/ccherrett/oom/wiki/images/yoshimi-1.png]]
<br />
The Yoshimi main window is your view into this excellent synth, and contains controls in a simple direct structure for the user. Controls are easy to read, and more or less self explanatory. Yoshimi is Jack Transport aware, and you can run/stop/return transport from within the main window using the icons on the right, near the top.

<h2>Controller Edit Dialog</h2>


[[https://github.com/ccherrett/oom/wiki/images/yoshimi-3.png]]

The Controller edit dialog opens when you press the controllers button in the Main Window, and is where you modify controller settings for the current part.
<br />

<h2>Banks and Patches</h2>

At the OpenOctaveProject, we tend to use Yoshimi as a software sound module, much like a hardware equivalent, with the presets as our patches. There are many to choose from arranged in banks, with the default set comprising 21 banks of patches, arranged in sound "types", with the exception of the Will J. Godfrey Collection, and the Chip bank set, both of which are mixed sound sets.

We have a Yoshimi.idf instrument set for OOM already built, that assumes the bank sequence in Yoshimi as the following:

1.  Arpeggios
2.  Bass
3.  Brass
4.  Choir_and_Voice
5.  Drums
6.  Dual
7.  Fantasy
8.  Guitar
9.  Misc
10. Noises 
11. Organ
12. Pads
13. Plucked
14. Reed_and_Wind
15. Rhodes 
16. Splitted 
17. Strings
18. Synth 
19. Synth_Piano
20. Will_J_Godfrey_Collection
21. Chip

You can of course modify the OOM .idf to suit your particular bank order, and patches. Ours is a basic default to get you started.

Yoshimi will respond to patch change data sent from OOM, so with our Yoshimi .idf in an OOM midi port, you can insert patch changes in a Yoshimi midi track, as you would for any patch driven sound source, like LS midimaps.

[ **yoshimi.idf** ](https://github.com/ccherrett/oom/wiki/yoshimi.idf)
<br />

<h2>Yoshimi Mixer</h2>

<br />
Yoshimi has it's own audio mixer built-in, in which you can set the levels for the 16 ports.
<br />
[[https://github.com/ccherrett/oom/wiki/images/yoshimi-2.png]]
<br />
<h2>Yoshimi and OOM midi</h2>
<br />
To setup a midi port for transmission of OOM midi data out to a running instance of Yoshimi is as for any other midi port creation, with the exception that the Dname is a jack device. (Which you may like to call, Yoshimi) Create the port, use the Yoshimi.idf for the port, designate the port as an "out" port, by pressing the "O" button, then press the arrow for the port in the "Out" column, and provided Yoshimi is running, you'll see a port for it.
<br/>
<h2>Yoshimi and OOM audio</h2>

The same normal port creation process is true for Yoshimi's audio. Create an input buss, and route Yoshimi's audio out, into the input buss. If you're happy to use Yoshimi's own mixer to set gain levels for all 16 ports, relative to each other, then you might only need 1 stereo audio input into OOM, for mixing with the rest of your project. If you want all the audio ports coming into OOM, for example, to record each Yoshimi channel separately, and automate the Yoshimi audio on 16 audio tracks in OOM, then you can set the Yoshimi mixer to the same gain level for all 16 channels, and do the finetuning in OOM.

Yoshimi is ideal for those scores and projects where you want something different, and has wealth of different sounds in its current set of banks and patches. You can also create your own, and save them as presets. Yoshimi is lightweight on CPU, and doesn't fall over when running full tilt, so it's ideal for use in a big project, where you have a lot going on at once.



*Work in Progress..*