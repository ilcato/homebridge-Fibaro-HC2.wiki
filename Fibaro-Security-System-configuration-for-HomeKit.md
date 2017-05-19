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


Example scene Lua code for SetNightArmed (device IDs are just examples):

```
--[[
%% properties
%% events
%% globals
--]]

fibaro:call(200, "setArmed", "0");
fibaro:call(201, "setArmed", "1");
fibaro:call(203, "setArmed", "0");
fibaro:call(204, "setArmed", "1");
fibaro:call(301, "setArmed", "0");
fibaro:call(310, "setArmed", "1");
fibaro:call(400, "setArmed", "0");

fibaro:setGlobal("SecuritySystem", "NightArmed")

```

* In Alarm Panel of Fibaro Home Center call the scene for setting SetAlarmTriggered in the global variable and take further actions (e.g.: play the siren).