Welcome to the JavaNogi_mod wiki!

To configure JavaNogi_mod just find each mods entry in config.toml and edit its options. By default each mod has 3 options.

enable determines if a mod is enabled or not. If set to true JavaNogi_mod will load the mod.
coalesce determines if a mod is able to coalesce into a single large script along side other scripts that have coalesce set to true. Most of the time, there is no reason to change the value of this unless you are authoring a script.
delay determines if a script should be loaded after all the other scripts. Most of the time, there is no reason to change the value of this unless you are authoring a script.
Another way of configuring JavaNogi_mod is by appending .coalesce, .delayed, or .disabled to the end of the filename just before the .js file extension. This causes the script to be treated as if it were configured that way in config.toml. Note: this method takes precedence over config.toml.

If a scripts filename doesn't appear in config.toml, it is ran by JavaNogi_mod normally (it is not coalesced, delayed, or disabled). JavaNogi_mod will issue a notice that the script is lacking a config.toml entry and that one should be created.
