## Sound Scares

Sound scares are random spooky noises that play during the night. They will play randomly at all players and will be one of the two sounds possible for scares. If sound scares are becoming disruptive to the server/world, players can disable them through the config file by changing `allow_scares` to `false`.

## Config
The config can be found in at `config/ditn/true_false_config.json5` or `config/ditn/number_config.json5` in your run folder. The options and their usage can be found below:
* **Enable Scares** - This option, when set to true or false, will determine if sound scares should play in the world
* **Scare Chance** - This option can be set to a number from 10 to 2,147,483,647. The default value is 9000 and this will set the chance for sound scares. It is important to note that the value does not represent percentages. A higher number means more rare, and a lower number means more common.
* **Headless Horseman Chance** - This option can be set to a number from 10 to 2,147,483,647. The default value is 8000 and will determine the chance for the Headless Horseman to spawn. It is important to note that the value does not represent percentages. A higher number means more rare, and a lower number means more common.