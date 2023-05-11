## Module Description

module name: unilib-config-utils

This module can create simple configs in .conf format. Configs can store different primitives and serialiseable objects. They also can contain
comments for each entry.

### Config Example

Here is an example of config for [Advanced Status](https://github.com/paulevsGitch/AdvancedStatusPlugin) plugin:

```java
config = Config.make(plugin, "config");
config.addEntry("replaceHealthAndStamina", true, "Replace health and stamina bars with custom", "Default is true");
config.addEntry("replaceHungerAndThirst", true, "Replace hunger and thirst icons with custom bars", "Default is true");
config.addEntry("useCustomIcons", true, "Use custom effect icons instead of built-in", "For example for broken bones status", "Default is true");
config.addEntry("customIconSize", 64, "Custom icons size (in pixels)", "Default is 64");
config.addEntry("hideOnScreenshots", true, "Hide custom UI during screenshot", "Default is true");
config.addEntry("screenshotKey", "F12", "Screenshot key (only detects when user take a screenshot)", "Default is F12");
config.addEntry("customBarHeight", 20, "Custom bars height (in pixels)", "Default is 20");
config.addEntry("customBarWidth", 500, "Custom bars width (in pixels)", "Default is 500");
config.addEntry("customBarGap", 8, "Gap between bars (in pixels)", "Default is 8");
config.addEntry("bottomOffset", 20, "Offset for custom bars from screen bottom (in pixels)", "Default is 20");
config.addEntry("sidesOffset", 20, "Offset for custom bars from screen sides (in pixels)", "Default is 20");
config.addEntry("barsBackgroundColor", "#000000E6", "Background color for bars (outline), in RGBA format", "Default is #000000E6");
config.addEntry("healthBarColor", "#B01A1AFF", "Color for health bar in RGBA (or RGB) format", "Default is #B01A1AFF");
config.addEntry("staminaBarColor", "#F7F027FF", "Color for stamina bar in RGBA (or RGB) format", "Default is #F7F027FF");
config.addEntry("hungerBarColor", "#2FC32CFF", "Color for hunger bar in RGBA (or RGB) format", "Default is #2FC32CFF");
config.addEntry("thirstBarColor", "#294BE1FF", "Color for thirst bar in RGBA (or RGB) format", "Default is #294BE1FF");
config.save();
```

`addEntry` method registeres a new config entry with default value and comments (String array).

While `addEntry` is same method for all object types getters are different per type, example:

```java
boolean useCustomIcons = config.getBool("useCustomIcons");
int sidesOffset = config.getInt("sidesOffset");
```

### Config Serializable

`ConfigSerializable` is a custom interface that allows to store object in the config (serialize) and restore its value back (deserialize).
It can be used to store enums or custom classes inside config, you just need to implement this interface for class or enum.