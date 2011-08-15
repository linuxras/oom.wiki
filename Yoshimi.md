Yoshimi is a linux only based synth as an offshoot of the more widely known multi-arch Zynaddsubfx. Yoshimi operates as a standalone app, and can be easily ported in and out of OOM, in much the same way as Linuxsampler. Late versions of Yoshimi respond to bank and patch messages from OOM, and there is a wealth of preset bank and patches that come with Yoshimi that can be triggered to load, and sound, in your OOM project.

This page is a brief description of how Yoshimi can be used with OOM, to possibly provide extra interesting effects for film-score, atmospheric soundscapes, and so on.

Yoshimi, like many standalone synths, is driven by midi, in this case jackmidi, and is structured to run as one midi port, with 16 channels to choose from, each of which can be loaded with a different instrument patch.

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


[yoshimi.idf](https://github.com/ccherrett/oom/wiki/yoshimi.idf)

To setup a midi port for transmission of OOM midi data out to a running instance of Yoshimi is as for any other midi port creation, with the exception that the Dname is a jack device. (Which you may like to call, Yoshimi) Create the port, use the Yoshimi.idf for the port, designate the port as an "out" port, by pressing the "O" button, then press the arrow for the port in the "Out" column, and provided Yoshimi is running, you'll see a port for it.

The same normal port creation process is true for Yoshimi's audio. Create an input buss, and route Yoshimi's audio out, into the input buss.



*Work in Progress..*