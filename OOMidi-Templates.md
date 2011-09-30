As an easy start option for new users, we've built some templates for OOM and Linuxsampler, and done so with a CC Licensed Sample Library called the **Sonatina Symphone Orchestra** (SSO). This SFZ format sample lib set was built by Mattias Westlund, and is licensed under the Creative Commons Sampling Plus 1.0 license.

*This page contains the following steps:*

* **Template Set**
* **Install Sonatina**
* **Run Linuxsampler and open OOM**



<h2>Template Set</h2>



The oomidi-templates are installed globally when OOM is installed, and will appear as a default template in OOStudio.



To function properly, the oomidi-template requires a correct installation of Linuxsampler  with the SFZ engine compiled in the app. 

Ensure that you download and install the latest version of Liblscp, which can be downloaded with:

**svn co https://svn.linuxsampler.org/svn/liblscp/trunk liblscp**

Ensure that you download and install the latest version of Libgig, which can be downloaded with:

**svn co https://svn.linuxsampler.org/svn/libgig/trunk libgig**

The latest build of Linuxsampler can be found in their Subversion repository, and can be downloaded with:

**svn co https://svn.linuxsampler.org/svn/linuxsampler/trunk linuxsampler**

cd to each directory in turn, and build the apps from there.

Follow the instructions in the included INSTALL files for each download. Note that the following command will need to be issued first, in each case, in order to create configuration files from svn downloads:

**make -f Makefile.cvs**


Once you've built Linuxsampler and the libs, and got everything correctly up and running with GIG and SFZ support, then you're ready for the next part of the process.

*Note that if you install the 3 Linuxsampler builds from a repo, the builds MUST be the latest svn builds. In Gentoo, we can do this with the "9999" ebuild. If your distro based versions are too old, then you'll need to build from svn, as described above.*



<h2>Install Sonatina</h2>


We're still trying to find a more permanent home for the SSO, but for the time being, you can download it from:

[ **Sonatina-Linux** ](http://www.zshare.net/download/928804050b47c140/ :target="_blank" )

(Right-click this link and select *open link in new tab*, to open as a new tab in your browser)


The sequence to install Sonatina in the correct directory is as follows, and we assume you've downloaded the archive to a folder called Downloads in your home directory:

**1** Open a terminal, and type:
     
     cd ~/Downloads

**2** Unarchive the Sonatina1.tar.bz2 file, with the following command:

     tar jxf sonatina1.tar.bz2

**3** Once you've unarchived Sonatina, open a terminal as root, and issue the following command:

     mkdir /usr/share/sounds/sonatina

This will create a directory in /usr/share/sounds, called **sonatina**. This is the new home for the SSO, and our templates require this path to be accurate. Note the lower case **s** in sonatina.

**4** Copy the unarchived SSO, as a complete folder, to /usr/share/sounds/sonatina, with the command:


     cp -Rf sonatina /usr/share/sounds/sonatina


**5** You should now have the Sonatina library installed on your system, in /usr/share/sounds/sonatina, and you can check this with the command:

     ls -lah /usr/share/sounds/sonatina/



<h2>Starting the session</h2>

To start the default oomidi-template session, open OOStudio, select oomidi-template, and run the session.

OOM will open after Jack and Linuxsampler, and you'll see the default oomidi-template OOM project.


There are three more steps to take before you get sound, and they are:

* Connect your midi keyboard into OOM
* Connect your Audio Outputs from OOM
* Define your midi input for midi tracks

Open the Connections Manager from the Settings menu, or by using the shortcut **F2**

Select the Midi Ports Tab. you'll see existing ports for ouptuts to Linuxsampler, and you'll need to create a new port for your midi input.

Go to the first undefined midi port in the list, which will be line <number> in oomidi-template.oom.

In the column **D-name**, press the little arrow, and a list will come up of your ALSA input devices, and any JACK midi devices if you're running -Xraw in Jack. Select the entry that is your midi keyboard, or midi input device. Go to the row of buttons on the left, and press the button in the column **I** (This denotes input) Make sure the **O** button is not green, but dark. (off)

Select the Audio Connections tab, and in the middle panel at the top, select Master. There will be 2 entries as our MASTER output is stereo. In the right hand panel you'll see a list of jack ports you can connect to. Select 1, and press connect. Choose the other Master entry in the middle panel, go to the right panel, and choose another jack port, then press connect. In the bottom panel you should have 2 new entries showing Master connected out to your system playback ports, quite possibly **system:playback_1**, and **system:playback_2**.


Final step.

Select a midi track, and press the Conductor tab in the Orchestra Pit on the left. At the bottom is a checkbox called Advanced, and if the advanced window is not already visible, check the box.

Just under the output port designation is a button called **In**.

Press it, and a list of ports will come up in a menu. Choose the Midi Input port you just created, and follow into the sub-menu. You'll see a list of midi channels, and an entry near the bottom called **Set Global Channel 1** Select this entry. 

*Global channel 1 sets the midi input channel 1 to all ports at once, or as the name implies, globally. We put this in so you only have to select the input once, instead of doing it for each and every track, manually.*

Remember:

**OOM tracks will only accept input if the track is Record Armed.**

Go to the track header you selected and press the Record button. It will show red.

Play your keyboard, and you should have sound.

If there's a problem then go through the steps again, and make sure you built your midi input port,  and connected the audio output ports, correctly.




