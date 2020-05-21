A topic rarely covered anywhere in modding guides and particularly in RimWorld is performance. How well your code runs is one of the most important things, as no matter how cool your mod is, if it makes the players game run at ten frames per second or freeze for a minute whenever a pawn is generated it will devalue your mod to the point where no one uses it.

## The performance analyzer
Dubwise has created a tool that allows analyzing performance. It is quite good, but not flawless. 
* Does well checking RimWorld's methods
* Including if your mod uses RimWorld's systems (inherited, overriden and patched methods)
* Seperate systems your mod adds have to be manually patched
* A patch or method can show up which is not directly at fault

As example for the last point, if you do something that messes with path-finding in a bad way, any mod that modifies path-finding will look like they are causing massive load, while in reality it's whatever is messing with the path-finding.

Regardless of those issues, it is still a great tool to test your integrated systems or added systems (with manual patching) or to see the impact of particular methods.

