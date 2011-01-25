This quickstart manual is defined as ongoing, and as a result, we offer no responsibility for errors or omissions, as we build it.


# OOM2 Midi and Audio Sequencer #




OOM2 is a linear midi and audio sequencer for Linux operating systems, both 32 and 64bit. Although some comparison could be made with commerical applications, like *Cubase* and *Logic* (Not to be construed as an endorsement of these applications), OOM2 was, and continues to be, built as a tool of use for composing, writing and recording midi and audio, and this defines it's role most clearly.


This manual is intended as a guide for users to get them started and running using OOM2.


**Introduction**

Using a DAW, like OOM2, to record and compose music isn't a new idea. Since computers first used a monitor, the concept of producing music of some sort or other has had a prominent place in the exploration of possibilities using a computer to perform tasks.
And in this context, and that of a DAW, the computer continues that role, as a tool of use. The same was true of the software, with a significant evolution of music based applications from DOS, and command line applications, to the complex graphically based interfaces we've come to assume is normal today. As hardware gets faster and more powerful, so software is written to exploit these attributes, and hardware and software regularly swap places in the priority with hardware more powerful, then software attempting to exceed hardware capability.

In the OOM2 build philosophy lies a common truth. The user experience is paramount. OOM2 may not be replete with irridescent, heavily saturated colours, or buttons that sing and dance when you press them with the mouse. That's not our goal, nor will it be in the future. OOM2 is 2D, functional, and the user workflow is powerful and user configurable. We seek to put the tools in the user's hands in the most efficient manner possible, and as we use OOM2 on a daily basis at the OpenOctaveProject, we're just as enthusiastic to reduce the number of unneccessary actions the user needs to use to perform a function, navigate, and perform the 3 essentials of DAW use, Input, Edit, Remove.

So you won't find endless menus, sub-menus, sub-sub-menus in OOM2, or a small army of popup windows to deal with. OOM2 does what it says on the tin.

In that spirit, let's continue.....






**Installation**

Our preferred Linux distro type is Gentoo. Using a Gentoo ebuild is simple, and source based. The OOM2 ebuild will pull in the required dependencies to build OOM2. (We are working towards our first release of OOM2, and hope to have an Ebuild in the Gentoo pro-audio overlay as soon as possible)

For those who want to build from source, ensure you have the following installed. (Please note  if some distros provide specifically built packages for OOM2, those distros may split required libs  and packages into something like “foo”, and “foo-dev”, so you may need to search for development packages if this is the case. We do not support or answer queries for distro specific problems or challenges. Please communicate with your distro packagers.

These Installation notes are taken from the README available with the source code.


OOMidi  ---  Open Octave Midi and Audio Editor

Welcome to OOMidi, the open source MIDI/Audio sequencer.

OOMidi is distributed under the GNU General Public License (GPL).
Please check out the file COPYING in this directory for more
details.


                                                    NOTICE                                                          

Some parts of OOMidi code are EXPERIMENTAL, and may well result 
in a CRASH, and who knows what other ill effects.               
RUN THIS SOFTWARE AT YOUR OWN RISK.                             


      **Requirements**
      

      - CMake >= 2.4 
        http:/www.cmake.org/HTML/Download.html

      - QT: Qt >= 4.2.0 
        ftp://ftp.trolltech.com/qt/source
        OOMidi does _not_ compile with older versions

      - gcc >= 4.x.x

      - libsndfile >= 1.0.1
        http://www.mega-nerd.com/libsndfile/

      - libsamplerate

      - JACK >= 0.103
          http://jackit.sourceforge.net/download/

      Optional:

      - fluidsynth >= 1.0.3 (formerly known as iiwusynth) from
        http://savannah.nongnu.org/download/fluid

      - OSC (Open Sound Control) 
      - DSSI (Disposable Soft Synth Interface) with support for DSSI vst plugins.
        (Both recommended - DSSI alone will have no DSSI GUIs. OSC alone does nothing, for now.)

      - LASH Audio Session Handler
      
      - ConTeXt (for building documentation, by default the build
               script tries to build documentation, can be
               disabled by setting ENABLE_DOCUMENTATION to OFF)


      **Compiling:**


      - Download source from https://github.com/ccherrett/oom

      - Command line to unpack source:
            tar xvofz oom-x.y.z.tar.gz 
         where x.y.z is the version number.
        Or just use a graphical de-compressor to unpack it somewhere.  

      - To compile OOMidi, run the following commands from the 
         top level directory where the source code was unpacked
         (the directory where THIS README FILE is): 
        
          # Create build directory. Choose any name like 'build'.
              mkdir build                                      
          # Enter build directory.
              cd build                                         
          
          # Create make system in the build directory.
          # Optional <Prefix> is the location to install OOMidi, default /usr/local.
          # Build type can be blank (to reset a previous cached type to 'empty'), 
          #  debug, release, RelWithDebInfo and MinSizeRel.
          # If no CMAKE_BUILD_TYPE is given at all, cmake uses either the previous 
          #  cached value, or else 'empty' (plain unoptimized).
          # ('Release' type is recommended, otherwise it builds a plain unoptimized program.)
              cmake -DCMAKE_BUILD_TYPE=release [-DCMAKE_INSTALL_PREFIX=<prefix>] ../
          
          # Compile oom
              make                                             
            
      - Install OOMidi:
              Run "make install"  (as root user)



      **running OOMidi**


      OOMidi is a realtime program which requires special rights to
      work poperly.
      Recommended setup:

      - check if you are running a sufficiently new linux kernel > 2.6.x

      - create an "audio" group if it does not already exists
        and put yourself into this group

      - make sure you can acces the realtime clock (RTC)
            chmod 660 /dev/rtc
            chgrp audio /dev/rtc

Note: Later versions of ALSA use an HPET timer, and install a symlink for RTC based applications.

      - make sure OOMidi can set the rtc clock:
            echo 8192 > /proc/sys/dev/rtc/max-user-freq
            inspect with:
            cat /proc/sys/dev/rtc/max-user-freq

      - for OOMidi to gain RT priviledges load the "realtime-lsm"
        modul; the modul should be configured to give all "audio"
        group members realtime priviledges

Note: The Realtime-lsm module is depreciated in later kernel verions. See your distro specific RT requirements for more up to date information on creating the “audio” group, and other related information.

      - some distros do not load the alsa sequencer module by default.
        if necessary, load the alsa sequencer module with:
            /sbin/modprobe snd-seq

      - start qjackctl
            - start JACK with qjackctl

      - start OOMidi
               /usr/local/bin/oomidi

      (JACK and all its clients (qjackctl & OOMidi) must run with the
      same user id)

     

 known bugs


- quite a few!


Let us know whether OOMidi works for you !!!
Have a look at the webpage http://www.openoctave.org for details.







































**Starting OOM2**

OOM2 can be started by typing 

oomidi

at the command line.

You can also start OOM2 with options and an existing project file, or midi file.

Example: 

oomidi -P ~/audio-projects/myfile.med

The following is a list of options oom2 will take:
            
-a start in midi-only mode 
-d debug mode: no threads 
-D debug mode: enable some debug messages 
-m debug mode: trace midi Input 
-M debug mode: trace midi Output 
-s debug mode: trace sync 
-P set real time priority to n (default: 50) 
-p don't load LADSPA plugins 
-v print version 

For most users, the majority of these options will be unnecessary, but may prove useful to experienced linux users with some debugging skills who have encountered a local problem.














OOM2 recognises the following file types:

OOM2 Configuration File ("~" refers to your home directory aka "/home/tux") 
  ~/.config/OOMidi/OOMidi.cfg
Hidden Project File; stores list of last projects 
  ~/.config/OOMidi/projects
Instrument folder of instrument sets
    ~/.config/OOMidi/Instruments/

OOM2 song file; internal OOM2 format 
 
**.oom**

midi file; can be imported 
 
**.mid**

karaoke: midi file with additional information; some types can be imported 
 
**.kar**

Stored midi parts, these are an alternative way of storing structures in muse. 
 
**.mpt**

Stored plugin presets 
 
**.pre**
 

Note that midifile can mean a standard MIDI file, or *.oom, *.oom.bz2, and *.oom.gz files.




Note: OOM2 does not currently import or open .RG files. (openoctavemidi version 1 files) We are working to develop a simple script that will perform this task, but note that a direct “translation” of formats may not be successful in every case. Users will have more success exporting their oom version 1 files, as standard MIDI files, then simply import these files into OOM2 as indicated above.









_____________________________________________________________________________________________________________________



**OOM2 windows.**

OOM2, like many midi and audio sequencers, is based on a central Arranger window where the user's work is laid out horizontally across the screen left to right. This is a familiar structure for linear sequencer, and OOM2 is similar in its design.

The following is a list of the windows available to the user, with a brief description of each.






**Arranger.**

The arranger window is the main canvas on which the user will create their song or project. The layout has been simplified where possible, giving the user as much space as possible for their masterpiece. Contrary to the often busy looking main windows of other applications, OOM2 keeps the look and feel simple, and keeps the controls for tracks, and tabs for other admin tasks, within the arranger window in the resource manager to the left of the screen.


![Arranger Window](https://github.com/ccherrett/oom/wiki/images/arranger2.png)

And another view with Midi and Audio together.

![Arranger Window](https://github.com/ccherrett/oom/wiki/images/arranger1.png)

**Pianoroll Editor**

If the arranger window is the overview of your project, the Pianoroll Editor (PR) is your working environment for the 3 DAW rules, Input/Edit/Remove. The OOM2 PR is extensively detailed to give you the most efficient workflow possible, with the trackinfo panel showing your part/track information, the patch sequencer, our in-house designed bank and patch manager and automated sequencer, and a working canvas that puts inputting, editing, and removing notes, and midi data at your fingertips.

![Pianoroll Window](https://github.com/ccherrett/oom/wiki/images/prview.png)

**Drum Editor**

The Drum Editor is a close relative of the PR, with some changes directly related to inputting and editing Drum notes and Midi Data.

(Pic of the Drum Editor)

**Event List Editor**

The Event List Editor is the text editor's workstation, where midi events and data are listed in a time sequential format, with clear distinctions between type, and the tools to manipulate the data, in a further window, with a complete set of parameter tools for all types of midi data, and events. 

(Pic of Event List Editor)

**Graphic Mastertrack Editor**

The graphical Mastertrack Editor is your window into the tempo and time signature(s) of your project. The GME interface is presented in a controller lane format, and gives the user the opportunity to create variations in Tempo for the project.

(Pic of GME)

**List Mastertrack Editor**

The List Mastertrack Editor is a list format representation of the tempo variations, and time signature(s) for your project. While some users may wish to use the GME, others may feel more comfortable editing midi tempo and TS data in a list format, and the LME is designed for that workflow choice.

(Pic of LME)

**Midiport/softsynth Editor**

The Midiport/softsynth Editor is your window for all your ports in and out, selection of instruments sets per port, and user defined addition of soft synth instances.

(Pic of MSE)

**Transport Bar**


The Transport Bar is a compact, and easy to follow window, for your transport controls.

(Pic of TB)

**Mixer**

The mixer is a detailed view of all the tracks and buss tracks in your project. The mixer can be more clearly defined by the user to show what he or she wishes, with an View menu in which the user can check on or off by track/buss type.


![Mixer Window](https://github.com/ccherrett/oom/wiki/images/mixer.png)


____________________________________________________________________________________________________________________

**Tracks**

OOM2's structure is based on track types, and the user adds or deletes whichever type of track they want. This sounds simple, and it is, as each track is colour coded, and it will take the user little time to recognise at a glance, what type of track they're looking at.

The track types are as follows:

**Midi**

(Pics of midi track in the arranger, and the associated mixer strip)

**Wave**

(Pics of wave track in the arranger, and the associated mixer strip)

**Audio Input**

(Pic of audio input strip mixer)

**Audio Output**

(Pic of audio output strip in the mixer)

**Aux**

(Pic of aux strip in the mixer)

**Synth**

(Pic of synth strip in the mixer)



_____________________________________________________________________________________________________________________

**The Arranger window**

(pic of the arranger window showing all elements)

The arranger window is the user's overall picture of his project. Here, he can set global project settings, record music, data, automation, in a canvas that contains all the tracks he has in his project. The OOM2 arranger is linear, and tracks are read and played from left to right. OOM2 differs a little from other sequencers, with the resource centre on the left, which is tabbed, and contains all information about a specified track, our unique designed and built OOM2 Patch Sequencer, with which the user can automate much of the work involved in handling large sample library banks and patches, and the global feature TrackViews, which has also been designed and built by our own team at the OpenOctaveProject.



At first glance, the OOM2 arranger window may seem a little...spartan in appearance compared to other DAWs. Contrary to what seems to be a case of one DAW following another, OOM2 starts with minimal defaults, and non-essential toolbars are not loaded by default. You can change this by right clicking on a vacant space in the window, and select which toolbars you want to see. Our OOM2 Resource Centre will, in time, contain many more functions, browsers, and menu items in unique tabs, and this will include in the future some toolbar items that the user is unlikely to use more than once or maybe twice in a session, if at all. Why have we done this? To give the user the maximum space in the main Arranger canvas as possible, and only load those commands and functions directly associated with working in the project.

**Menu Bar**

(pic of menu bar)

At the top left of the window is the menu bar. A standard user tool that accesses many commands and function, the menu bar is fairly typical in it's layout, and the user can browse the entries using the mouse, or shortcut keys.


**Resource Centre**

(pics of resource centre showing each tab in turn)

On the left is our OOM2 Resource Centre, and this tabbed dock is your space for track parameters, the Patch Sequencer, and Trackviews. User friendly in layout, and powerful in function, the Resource Centre is a working tool to aid your workflow and promote more efficient use, reducing the admin involved in creating music on a computer, and giving you more time to create that music.

**Main Canvas**

(pic of main canvas showing track headers and the canvas with music already on it)

The Main Canvas is your creative pallette, where you add tracks, and perform the 3 main DAW tasks, input,edit and remove, for your entire project. Whether you are viewing all your tracks, or selected tracks using the TrackView feature, the main canvas is likely to be where you spend most of your time, and with that in mind we've made it as efficient to use as possible.

**Ruler Window**

(pic of the ruler bar with some markers in place)

Above the main canvas is the ruler window. This is your timeline, and an "always on" visual reference of where you are in your project. The ruler contains not only time measured in bars and beats, but a marker strip where you can make note of reference points in your music. The ruler also has 2 indicators, left and right, which function as recording points. These are Punch In Punch Out indicators, so you can set a range using left and right, move your playback cursor (PB for short) to a point before the leftmost marker, and press record. Recording will only take place between the indicators, and will cease once the PB has passed the rightmost indicator.

**Bottom of the Window**

(Pic of all the controls on the bottom strip of the window)

At the bottom of the Arranger window we've put those controls and icons that we consider the user will want to have in view all the time, but not oocupying valuable screen space elsewhere. From the left is the spinbox containing the current pointer position in the timeline. Then we have the grid dropdown button in which the user can set the grid size for the main window, and regulate the increments at which the PB cursor can move across the main canvas, left and right. Further across towards the right is firstly the tools icons, which the user can click to activate a particular tool he wishes to use, and the all important transport icons, and midi panic button. All the transport functions are hotkeyed, so the user can quickly manage transport, and there is an additional dedicated Transport bar, if the user wants a more detailed transport management choice.

_________________________________________________________________________________________________________________________

**Using the Arranger Window features**




































*Work in progress....*