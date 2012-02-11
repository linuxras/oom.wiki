<h3>Creating Instrument Maps</h3>

Before you start you should have already download and installed LinuxSampler SVN version.
To create an MIDI instrument map for import into OOMidi requires the following steps.

<br/>
1: Download and jsampler (Fantasia)

2: Run Linuxsampler $ linuxsampler

3: Run jsampler $ java -jar Fantasia-<version>.jar

4: Click the Create MIDI Instrument Map
<br/>
[[https://github.com/ccherrett/oom/wiki/images/midimap_buttons.png]]

5: Give your instrument Map and name
<br/>
[[https://github.com/ccherrett/oom/wiki/images/new_midimap.png]]
<br/>
[[https://github.com/ccherrett/oom/wiki/images/new_map_created.png]]

6: Click Create New MIDI Instrument
<br/>
[[https://github.com/ccherrett/oom/wiki/images/instruments_buttons.png]]
<br/>
[[https://github.com/ccherrett/oom/wiki/images/new_map_created.png]]
<br/>
Complete the form in the two pages of the dialog as shown
<br/>
[[https://github.com/ccherrett/oom/wiki/images/new_instrument_page1.png]]
<br/>
[[https://github.com/ccherrett/oom/wiki/images/new_instrument_page2.png]]

You will result in the instrument box looking as follows.
<br/>
[[https://github.com/ccherrett/oom/wiki/images/instrument_created.png]]

You may repeat step 6 to add more instruments and banks to this MIDI Map.

7: Run OOMidi $ oomidi

8: Select the menu Midi->Edit Instruments and Click the Import Instruments button
<br/>
[[https://github.com/ccherrett/oom/wiki/images/instrument_editor.png]]

10: In the resulting dialog Click List Instruments, if your instrument is shown in the list
check the checkbox and Click Import, if the import was successfull you will see it list with the save
file path. Check the instrument and click Save.
<br/>
[[https://github.com/ccherrett/oom/wiki/images/import_dialog.png]]

11: Close the import dialog and the Instrument Editor window.

12: Right click in the track header area and select Add MIDI Track, Select your instrument and 
the mappings and ports should be created for you in LinuxSampler.

This document is a workin progress....
