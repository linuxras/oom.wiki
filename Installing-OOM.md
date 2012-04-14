<br />
Ubuntu packages can be found as PPAs here: 
<br />
<br />
<h3>https://launchpad.net/~kxstudio-team/+archive/openoctave</h3>
<br />
<br />
Gentoo users can install like this: 
<br />
<br />
<h3>layman -a oomidi</h3>
<br />
<br />
GIT clone the Latest development source code from here: 
<br />
<br />
<h3>git clone git://git.openoctave.org/oom.git</h3>
<br />
<br />
Download the OpenOctaveMidi-2011 source code from here: 
<br />
<br />
[ <h3>OpenOctaveMidi-2011</h3> ](https://github.com/ccherrett/oom/wiki/oom-2011.3.1.tar.gz)
<br />
<br />
**OpenOctaveMidi is an opensource project, licensed as GPL v2**.

The following Linux Distributions have pre-packaged binaries of OOMidi-2011.

[[https://github.com/ccherrett/oom/wiki/images/kxstudio.png]]  **KXStudio** 
<br />
[[https://github.com/ccherrett/oom/wiki/images/archlinux-icon-crystal-64.png]]    **Arch-AUR** 
<br />

<br />
____________________________________________________________________________________
<br />

*This page contains the following sections:*
* **Installation**
* **Requirements**
* **Installing Linuxsampler**
* **Install Sonatina**
* **Compiling from Source**
* **Starting OOM from OOStudio**
* **Starting OOM**


<h2>Installation</h2>


For those who want to build from source, ensure you have the following installed. 

*Please note.  If some distros provide specifically built packages for OOM, those distros may split required libs and packages into something like “foo”, and “foo-dev”, so you may need to search for development packages if this is the case. We do not support or answer queries for distro specific problems or challenges. Please communicate with your distro packaging specialists.*


OOMidi is distributed under the GNU General Public License (GPL).


<h3>Requirements</h3>

- CMake >= 2.4 http:/www.cmake.org/HTML/Download.html
- QT: Qt >= 4.5.0 ftp://ftp.trolltech.com/qt/source OOMidi does _not_ compile with older versions
- gcc >= 4.4.x
- libsndfile >= 1.0.23 http://www.mega-nerd.com/libsndfile/
- libsamplerate >= 0.1.7  http://www.mega-nerd.com/SRC/
- JACK >= 0.121.0 http://jackaudio.org/download
- Liblscp >=0.5.6 http://www.linuxsampler.org/
* For LV2. The latest LV2core version, plus the latest **Lilv**, **sord**, **suil**,  and **serd** libraries. **http://www.drobilla.net/**

<h2>Installing Linuxsampler</h2>

Open Opctave Studio relies heavily on Linuxsampler and needs current versions of liblscp, libgig and linuxsampler that have sfz support.

Ensure that you download and install the latest version of Liblscp, which can be downloaded with:

**svn co https://svn.linuxsampler.org/svn/liblscp/trunk liblscp**

Ensure that you download and install the latest version of Libgig, which can be downloaded with:

**svn co https://svn.linuxsampler.org/svn/libgig/trunk libgig**

*Note that libgig must be installed before linuxsampler.*

The latest build of Linuxsampler can be found in their Subversion repository, and can be downloaded with:

**svn co https://svn.linuxsampler.org/svn/linuxsampler/trunk linuxsampler**

cd to each directory in turn, and build the apps from there.

Follow the instructions in the included INSTALL files for each download. Note that the following command will need to be issued first, in each case, in order to create configuration files from svn downloads:

**make -f Makefile.cvs**

Once you've built Linuxsampler and the libs, and got everything correctly up and running with GIG and SFZ support, then you're ready for the next part of the process.

*Note that if you install the 3 Linuxsampler builds from a repo, the builds MUST be the latest svn builds. In Gentoo, we can do this with the "9999" ebuild. If your distro based versions are too old, then you'll need to build from svn, as described above.*

You can check that your linuxsampler version is current svn by doing this from a command line:

linuxsampler --version

This results in something like this on my computer:

LinuxSampler 1.0.0.svn18

If it says something like this:

LinuxSampler 1.0.0.cvs10

You have the wrong version. Linuxsampler is no longer in a cvs repository. So please follow the above instructions and uninstall the linuxsampler, libgig and liblscp you are running.


<h2>Install Sample Libraries</h2>

Open Octave Provides a great starting point for making music using samples. You must download the samples to use them. To download samples do the following:

run: oostudio, go to the Downloads tab and download the samples you would like to use. Easy!


<h2>Compiling OOMidi-2011 from source</h2>


* Download source from [ **OpenOctaveMidi-2011** ](https://github.com/ccherrett/oom/wiki/oom-2011.3.1.tar.gz)
* Command line to unpack source: 

       
         tar zxvf oom-2011.3.1.tar.gz


or just use a graphical de-compressor to unpack it somewhere.


To compile OOMidi, run the following command from the top level directory where the source code was unpacked (the directory where the README file is):

        ./compile_oom.sh


OOM is installed by default into /usr/local.


Then cd into the build directory with:

       
         cd build


Compile OOM with the following command:


      sudo make install 




Remember:

**OOM tracks will only accept input if the track is Record Armed.**

Go to the track header you selected and press the Record button. It will show red.

Play your keyboard, and you should have sound.


The team and fellow users can be found on IRC, at #openoctave (freenode) You can also use the Live Support feature on our website here: http://www.openoctave.org/irc


<h2>Starting OOM</h2>


OOM can be started by typing:

            oomidi


You can also start OOM with options and an existing project file, or midi file. Example: 

       oomidi ~/audio-projects/myfile.oom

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

* OOM Configuration File  /home/user/.config/OOMidi/OOMidi.cfg
* Hidden Project File; stores list of last projects /home/user/.config/OOMidi/projects
* Instrument folder of instrument sets /home/user/.config/OOMidi/Instruments/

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
