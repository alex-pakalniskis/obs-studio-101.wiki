## Utility plugins
### [Move transition](https://obsproject.com/forum/resources/move-transition.913/)
I use this plugin to move Sources around the screen during streams

After installing the plugin, re-open OBS then select "Move" from Scene Transitions section

![image](https://user-images.githubusercontent.com/43630382/200692372-606ab2f2-7ce5-43c5-813d-769be73d4579.png)

While I mostly use defaults, I do change one setting.
* Click the three vertical dots symbol in Scene Transitions section then click Properties
* Set Matched items > Transition scale type to "Stretch: Scale and stretch the sources to the size of the transition"
* Click OK

![image](https://user-images.githubusercontent.com/43630382/200692435-461b3655-2a3f-4b50-9747-a59f20b85377.png)

### [OBS MIDI](https://obsproject.com/forum/resources/obs-midi.1023/)
I use this plugin to "convert" my MIDI controller into a bootleg Streamdeck for scene switching during streams

After installing the plugin, plug in your MIDI device and restarting OBS:
* Click Tools drop-down menu and select OBS MIDI Settings
* In the Devices pane, select your USB MIDI device from Devices and select the "Enabled" button
    * My device has two entries so I select the second channel to control the hardware buttons for scene switching

![image](https://user-images.githubusercontent.com/43630382/200693911-e751e854-3150-4bc7-9120-f9fadd573d6f.png)

* Switch to the Configure pane
* Click Listen Many
* Click the hardware button you want to use for mapping a scene transition then select the scene in "Scene*" dropdown.
* Click "Add Mapping"

![image](https://user-images.githubusercontent.com/43630382/200694060-9b738326-e258-406b-a422-028d252724e8.png)

Now you can toggle between OBS Scenes using a hardware MIDI controller, no streamdeck or hotkeys required

![image](https://user-images.githubusercontent.com/43630382/200694249-a3e01e91-475f-40ee-801e-d7a8de65e2c3.png)

