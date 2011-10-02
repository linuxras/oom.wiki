As an easy start option for new users, we've built some templates for OOM and Linuxsampler, and done so with a CC Licensed Sample Library called the **Sonatina Symphone Orchestra** (SSO). This SFZ format sample lib set was built by Mattias Westlund, and is licensed under the Creative Commons Sampling Plus 1.0 license.


* **Note. There's a known issue that trying to run jack when alsa is busy might crash OOStudio. We're aware of this, and working on it. Make sure you can start Jack normally before starting OOStudio.** *


*This page contains the following:*

* **Functions**
* **Starting a Session**

<h2>Functions</h2>


<h2>Starting the session</h2>

[[https://github.com/ccherrett/oom/wiki/images/oostudio-create-new-1.png]]

To start the default oomidi-template session, open OOStudio, select **OOMidi_Orchestral_Template**, name the session, and give it a location. Press the create new button at the bottom of the window, and a dialog will open asking you if you want to run the session. Press OK.

OOM will open after Jack and Linuxsampler, and you'll see OOM open with the name of the project session you just created.


There are three more steps to take before you get sound, and they are:

* Connect your midi keyboard into OOM
* Connect your Audio Outputs from OOM
* Define your midi input for midi tracks

Open the Connections Manager from the Settings menu, or by using the shortcut **F2**

Select the Midi Ports Tab. You'll see existing midi output ports to Linuxsampler, and you'll need to create a new port for your midi input.

Go to the first undefined midi port in the list, which will be line 32.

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


The team and fellow users can be found on IRC, at #openoctave (freenode)

