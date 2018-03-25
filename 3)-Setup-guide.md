# 0) Connect the hardware
1. Plug in all usb things likes soundcards, Xbox 360 wireless adaptor, Traktor X1, etc
2. Connect the DJ Hero controller to the wireless adaptor as you would a normal Xbox 360 control pad.

# 1) Set up LoopMIDI

1. Install and Open the right version of LoopMIDI for your operating system (Note: The version I used and tested was for 64bit Windows 10)
2. In the "New port-name" box enter "ToTraktor" and click the little "+" icon bottom left corner of the application.
3. That should create a new virtual midi port called ToTraktor in the app which loops something like this:

![LoopMIDI Traktor grab](https://i.imgur.com/xHwENYu.png)

# 2) Set up Pure Data Extended

1. Install the right version of "Pd-Extended" for your OS and open it
2. In the main Pd app window go to Media > MIDI Settings
3. Click on the none button under "Output Devices", select "ToTraktor" and click OK
4. Open the "TM Xbox DJ Hero platter.pd" file.
5. In the top left of the script the page that opens, click on the row of black squares until the Pd debug window says something like:

![pure data 1](https://i.imgur.com/3ADyVk8.png)
6. Click the little toggle X in the square to switch the controller On

![Pure data 2](https://i.imgur.com/iLiVAkl.png)

# 3) Set up Traktor
1. Open Tracktor and open the Preferences panel
2. Click on the Export button and back up your current Traktor settings.
Do not skip this step. Seriously.
3. Click Import and load the "DJ Hero + X1 mk2.tsi" file
4. Close the Preferences.

You should now be good to go.
