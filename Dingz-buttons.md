## Dingz buttons:  where is my flip switch?

Stateful Programmable Switches (i.e. "flip switches") are [not anymore exposed in HomeKit](https://github.com/ebaauw/homebridge-hue/issues/54). However, the "ProgrammableSwitchOutputState" Characteristic added to a "StatelessProgrammableSwitch" (i.e. a push button), can be read out -- and used -- by third-party apps for HomeKite. This allows advanced users to create automations not only based on the button events, but also based on a state that's toggled with each (single) press of the button.

In order to make use of this feature, you need to install one of the many third-party HomeKit apps and create automations based on the "ProgrammableSwitchOutputState". This will allow you, for example, to assign one automation to the "ON" (1) and one automation to the "OFF" (0) state which in turn can turn on or off whatever Lights, Fans, or other "switchable" accessories in HomeKit.



