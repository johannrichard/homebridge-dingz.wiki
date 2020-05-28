## Dingz buttons:  where is my flip switch?

Stateful Programmable Switches (i.e. "flip switches") are [not anymore exposed in HomeKit](https://github.com/ebaauw/homebridge-hue/issues/54). However, the "ProgrammableSwitchOutputState" Characteristic added to a "StatelessProgrammableSwitch" (i.e. a push button), can be read out -- and used -- by third-party apps for HomeKit. This allows advanced users to create automations not only based on the button events, but also based on a state that's toggled with each (single) press of the button.

In order to make use of this feature, you need the latest nightly of the DingZ plugin (`npm I homebridge-dingz@testing`) and have to install one of the many third-party HomeKit apps and create automations based on the "ProgrammableSwitchOutputState". This will allow you, for example, to assign one automation to the "ON" (1) and one automation to the "OFF" (0) state which in turn can turn on or off whatever Lights, Fans, or other "switchable" accessories in HomeKit.

### DingZ Accessory Properties

The following is a screenshot from the "Home Plus" app, other apps might look similar:

Besides the Button Event properties which will be exposed in Home as Push Buttons, you see the "Output State" property which can either be `0` or `1`.

[[images/DingZ Output States.png|alt=DingZ Output States]]

### Flip-Switch Automation
By creating two automations (for "ON" and "OFF") and assignin these to the accessories / scenes you want to toggle, you can then implement a "flip-switch" behaviour, despite HomeKit itself not exposing these:

[[images/DingZ Flip-switch ON.png|alt=DingZ ON Automation]]

*Flip-switch "ON"*

[[images/DingZ Flip-switch OFF.png|alt=DingZ OFF Automation]]

*Flip-switch "ON"*

[[images/DingZ Flip Switch Automation.png|alt=DingZ Automation]]

*ON/OFF Automations*