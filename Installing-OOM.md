<br />
<br />
This quickstart manual is defined as ongoing, and as a result, we offer no responsibility for errors or omissions, as we build it.

Once you've successfully installed OOM, and you wish to start your OOM journey, go to the Getting Started wiki page here:

[ **Getting Started** ](https://github.com/ccherrett/oom/wiki/Getting-Started)


Download the OpenOctaveMidi-2011 source code from here [ **oomidi-2011** ](https://github.com/ccherrett/oom/wiki/oomidi-2011.tar.gz)


<h2>OpenOctave Midi and Audio Sequencer (OOM)</h2>



OOM is a linear midi and audio sequencer for Linux operating systems, both 32 and 64bit. Although some comparison could be made with commercial applications, like *Cubase* and *Logic* (Not to be construed as an endorsement of these applications), OOM was, and continues to be, built as a tool of use for composing, writing and recording midi and audio, and this defines it's role most clearly.


The Quick-Start manual is intended as a guide for users to get them started and running using OOM.


 **Introduction** 

Using a DAW, like OOM, to record and compose music isn't a new idea. Since computers first used a monitor, the concept of producing music of some sort or other has had a prominent place in the exploration of possibilities using a computer to perform tasks.
And in this context, and that of a DAW, the computer continues that role, as a tool of use. The same was true of the software, with a significant evolution of music based applications from DOS, and command line applications, to the complex graphically based interfaces we've come to assume is normal today. As hardware gets faster and more powerful, so software is written to exploit these attributes, and hardware and software regularly swap places in the priority with hardware more powerful, then software attempting to exceed hardware capability.

In the OOM build philosophy lies a common truth. The user experience is paramount. OOM may not be replete with iridescent, heavily saturated colors, or buttons that sing and dance when you press them with the mouse. That's not our goal, nor will it be in the future. OOM is 2D, functional, and the user workflow is powerful and user configurable. We seek to put the tools in the user's hands in the most efficient manner possible, and as we use OOM on a daily basis at the OpenOctaveProject, we're just as enthusiastic to reduce the number of unnecessary actions the user needs to use to perform a function, navigate, and perform the 3 essentials of DAW use, Input, Edit, Remove.

So you won't find endless menus, sub-menus, sub-sub-menus in OOM, or a small army of popup windows to deal with. OOM does what it says on the tin.

In that spirit, let's continue.....






<h2>Installation</h2>


Our preferred Linux distro type is Gentoo. Using a Gentoo ebuild is simple, and source based. The OOM2 ebuild will pull in the required dependencies to build OOM. We have our own overlay, which Gentoo users can install as root with the command:
<br />

**layman -a oomidi**
<br />



For those who want to build from source, ensure you have the following installed. 

*Please note.  If some distros provide specifically built packages for OOM, those distros may split required libs and packages into something like “foo”, and “foo-dev”, so you may need to search for development packages if this is the case. We do not support or answer queries for distro specific problems or challenges. Please communicate with your distro packagers.*


OOMidi is distributed under the GNU General Public License (GPL).


<h3>Requirements</h3>

- CMake >= 2.4 http:/www.cmake.org/HTML/Download.html
- QT: Qt >= 4.5.0 ftp://ftp.trolltech.com/qt/source OOMidi does _not_ compile with older versions
- gcc >= 4.4.x
- libsndfile >= 1.0.1 http://www.mega-nerd.com/libsndfile/
- libsamplerate >= 0.1.7  http://www.mega-nerd.com/SRC/
- JACK >= 0.121.0 http://jackit.sourceforge.net/download/

**Optional:**

* fluidsynth  from http://savannah.nongnu.org/download/fluid
* OSC (Open Sound Control) - DSSI (Disposable Soft Synth Interface) with support for DSSI. (Both recommended - DSSI alone will have no DSSI GUIs. OSC alone does nothing, for now.)
* LASH Audio Session Handler
* ConTeXt (for building documentation, by default the build script tries to build documentation, can be disabled by setting ENABLE_DOCUMENTATION to OFF)
* For LV2. The latest **Lilv**, **sord**, and **serd** libraries. 

*Note. LV2 has changed to these libs fairly recently, and we've built the host structure for LV2 in OOM based on LILV and its associates. The older SLV2 lib, if installed, will take precedence as a legacy fallback, however we're not supporting SLV2 going forward, and will continue to finetune LV2 effects support in OOM based on the LILV libs. If you wish to take advantage of the stable and more modern LILV libs for LV2, then turn off SLV2 in the cmake file, or uninstall SLV2, and install LILV instead, as a more general update for LV2 across your system.*

Gentoo users will find 9999 ebuilds for these libs in the **pro-audio** overlay. Other distros may, or may not, have the latest builds. If in doubt, install from source by downloading the 3 libs from **www.drobilla.net**.

 

<h3>Compiling from source</h3>


* Download source from [ **OOMidi-2011** ](https://github.com/ccherrett/oom/wiki/din-1.7.3.tar.gz)
* Command line to unpack source: 

       
         tar xvofz oom-2011.tar.gz


or just use a graphical de-compressor to unpack it somewhere.


To compile OOMidi, run the following commands from the top level directory where the source code was unpacked (the directory where the README file is):

Create build directory. Choose any name like 'build'.


        mkdir build

Enter build directory.

        cd build

Create make system in the build directory.


OOM is installed by default into **/usr/local.**


Build type can be blank (to reset a previous cached type to 'empty'),debug, release, RelWithDebInfo and MinSizeRel. 

If no CMAKE_BUILD_TYPE is given at all, cmake uses either the previous cached value, or else 'empty' (plain unoptimized). 

('Release' type is recommended, otherwise it builds a plain unoptimized program.) 

**cmake -DCMAKE_BUILD_TYPE=release [-DCMAKE_INSTALL_PREFIX=] ../**


*Note. There is an autoinstall script in the top level directory, called **install.sh**. This script will automatically build OOM, so if you're not sure of what to do, then run the script from it's directory, by typing:*

        ./install.sh

Then cd to the build directory. and compile oom following the instructions below.


Compile oom:

        make

-To install OOMidi, run: 

        make install (as root user)


<h2>Running OOMidi</h2>


OOMidi is a realtime program which requires special rights to work properly.

Recommended setup:

- check if you are running a sufficiently new linux kernel > 2.6.x - create an "audio" group if it does not already exists and put yourself into this group

- make sure you can access the realtime clock (RTC)

        chmod 660 /dev/rtc

        chgrp audio /dev/rtc

Note: Later versions of ALSA use an HPET timer, and install a symlink for RTC based applications. 
For newer kernels with the portable rtc interface
            
        chmod 660 /dev/rtc0
            
        chgrp audio /dev/rtc0

_______________________________________________________
	
 * create a udev rule for the permissions in this file: /etc/udev/rules.d/85-hwclock.rules, and add:

      KERNEL=="rtc0", GROUP:="audio"

________________________________________________________

Make sure OOMidi can set the rtc clock: 

        echo 8192 > /proc/sys/dev/rtc/max-user-freq

and check it with: 

        cat /proc/sys/dev/rtc/max-user-freq

For newer kernels there is a new portable rtc interface that is configured
        via the /sys filesystem.
            
        echo 2048 >/sys/class/rtc/rtc0/max_user_freq
            
        echo 2048 >/proc/sys/dev/hpet/max-user-freq
			
check with:
			
        cat /sys/class/rtc/rtc0/max_user_freq
			
        cat /proc/sys/dev/hpet/max-user-freq

______________________________________________________

- some distros do not load the alsa sequencer module by default. if necessary, load the alsa sequencer module, as root, with:

        /sbin/modprobe snd-seq



<h2>Starting OOM</h2>


OOM can be started by typing

        oomidi

at the command line.

You can also start OOM with options and an existing project file, or midi file. Example: oomidi -P ~/audio-projects/myfile.oom

The following is a list of options OOM will take:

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

* OOM Configuration File ("~" refers to your home directory aka "/home/tux") ~/.config/OOMidi/OOMidi.cfg
* Hidden Project File; stores list of last projects ~/.config/OOMidi/projects
* Instrument folder of instrument sets ~/.config/OOMidi/Instruments/

OOM recognizes the following file types:

Default OOM format 

**.oom** 

midi file; can be imported and exported

**.mid**

karaoke: midi file with additional information; some types can be imported

**.kar**

Stored midi parts, these are an alternative way of storing structures in OOM.

**.mpt**

Stored plugin presets

**.pre**

known bugs = quite a few!

Let us know whether OOMidi works for you !!!

Have a look at the webpage http://www.openoctave.org for details.

Note: OOM does not currently import or open .RG files. (openoctavemidi version 1 files) We are working to develop a simple script that will perform this task, but note that a direct “translation” of formats may not be successful in every case. Users will have more success exporting their oom version 1 files, as standard MIDI files, then simply import these files into OOM as indicated above.
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>

*Work in progress.....*