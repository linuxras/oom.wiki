**Creating a project.**
<br />
<br />
<br />
We hope you've had a look at our quick start pages, and familiarised yourself with the components in OOM2. Creating a project in OOM2 is simple, and this guide to walk you through the stages involved.

We'll start with **Midi**.

Midi in OOM2 is, like any track based component, comprised of inputs and outputs. In a midi track, the input is usually provided by a hardware device, like a midi keyboard, or controller surface of some kind. The output from a midi track goes to any software or hardware device that is capable of receiving midi data, like a software or hardware sampler. In the examples to follow, our midi input device is a midi keyboard, and the output is the excellent OpenSource sampler, LinuxSampler.

An OOM2 midi track needs to following additional component, which is a midi instrument set (*.idf). By default, a midi track in OOM2 opens with a default GM bank and patch instrument set. Those familiar with the GM standard will quickly recognise the patches.

There is a seperate section on creating a midi instrument set, and we recommend you read that first, then come back here. (link to page)
When you've created one or more instrument sets of your choice, if you don't wish to use the standard GM set, go to the menu Global Settings, and select the option "Midiports/softsynth".
This will open a popup window, and you'll see the main midi port list, and a section for softsynths.

(pic of midiport popup)


Starting from the top left of this window, the functions are:




