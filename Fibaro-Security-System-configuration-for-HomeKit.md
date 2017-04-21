In config.json:
* add the parameter:

```"securitysystem": "enabled"```

In Fibaro Home Center:
* Create a GlobalVariable named SecuritySystem with the following values:


		. StayArmed
		. AwayArmed
		. NightArmed
		. Disarmed
		. AlarmTriggered

* Create a scene for setting arming status of devices and update the previous global variable. Scene names must be:


		. SetStayArmed
		. SetAwayArmed
		. SetNightArmed
		. SetDisarmed
		. SetAlarmTriggered

* Scene must have flag "Do not allow alarm to stop scene while alarm is running" checked.


