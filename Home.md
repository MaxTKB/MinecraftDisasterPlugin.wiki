Welcome to the MinecraftDisasterPlugin wiki!

* Commands:
  * /disaster - Main command for the disaster plugin, other commands are sub-commands of this. Alternatives are /d and /dis.
  * /disaster enable <time> <countdown> - Will start the disaster cycle after "countdown" amount of time in seconds and will perform a disaster every "time" amount of time (in minutes). For example, if you run /disaster enable 3 5, a five second countdown timer will start, then the disaster cycle will begin and a random disaster will occur every three minutes. If no time or countdown is given, default values will be used instead. Default time is five minutes and default countdown is 10 seconds. Alterative version of the command is /disaster start <time> <countdown>
  * /disaster disable - Will stop the disaster cycle. Alterative version of the command is /disaster stop.
  * /disaster force <disasterId> - Will perform a given disaster. For example if you run /disaster creeper, it will perform the Charged Creeper disaster.
  * /disaster force potion <effectId> - Will perform the Potion Effect disaster with a given effectId. If no effectId is given it will perform the disaster with a random effect.
  * /disaster force health restore - Will restore player health to default value (20.0 or 10 hearts). Used as a failsafe if the user stops the disaster cycle, or disconnects before health has been automatically restored.
  * /disaster time <time> - Allows you to set the time between disasters without starting the disaster cycle.
  * /disaster countdown <countdown> - Allows you to set the countdown without starting the disaster cycle.
