# Config Files

KerbalHealth uses [ModuleManager](http://forum.kerbalspaceprogram.com/index.php?/topic/50533-121-module-manager-275-november-29th-2016-better-late-than-never/)'s config files to add health-related effects to parts using `ModuleKerbalHealth` part module.

The module has these fields:
* `hpChangePerDay`: Flat HP change per day for affected crew members. `hpChangePerDay = 1` means that every affected crew member will gain 1 additional Health Point per day while this module is active. It is not recommended to use this field to increase kerbals' health as it can unbalance the game.
* `hpMarginalChangePerDay`: Marginal HP change for affected crew members. A positive value means that this percentage of lacking HP (i.e. MaxHP - CurrentHP) will be recovered every day. A negative value (not used in default configuration) means that this percentage of current HP will be lost every day. Note that this value is in percent, so `hpMarginalChangePerDay = 2` means that 2% will be regained.
* `partCrewOnly`: If true, this part affects only crew inside it. Otherwise, the entire vessel will be affected. Default is false.
* `ecConsumption`: Electric Charge consumption per second while the module is active. If the vessel runs out of power, the module automatically shuts down. Click "Health Module" in part right-click menu to reactivate.
* `ecConsumptionPerKerbal`: Electric Charge consumption per second for every affected kerbal while the module is active. Note that, by default, all vessel crew is affected, so you might end up with quite a big figure here for large ships.
* `alwaysActive`: If true, the module cannot be turned off, even if it runs out of Electric Charge. It is recommended that you only enable this if the module doesn't use any EC. Default is false.
* `active`: Is the module enabled from the start? Default is true.

## Example

	@PART[mk1pod]
	{
		MODULE
		{
			name = ModuleKerbalHealth
			partCrewOnly = true
			hpMarginalChangePerDay = 2
			ecConsumption = 0.25
		}
	}

This amends that Mk1 Command Pod by adding a KerbalHealth module, which gives a +2% marginal change bonus to the pod's crew and takes 0.25 EC per second.