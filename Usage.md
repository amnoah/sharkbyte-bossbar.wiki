The entirety of this project is built around the `SBBossBar` class. A `SBBossBar` object represents the boss bar of an individual player, meaning an object must be initialized for each player.

# Initializing a SBBossBar object

## SBBossBar#createBossBar

Because the method for creating a boss bar is extremely different in 1.8.x and 1.9+, boss bars are broken into two objects:
- `LegacyBossBar` for 1.8.x.
- `ModernBossBar` for 1.9+.

A universal constructor is available in the `SBBossBar` interface using `SBBossBar#createBossBar`. This will automatically generate the correct object for the present protocol version.

### Permanent values

- `user`: This is the PacketEvents user that this boss bar belongs to. This is used to send packets.

### Changeable values

- `text`: This is the text that should be displayed on the boss bar.
- `health`: This is a float representing the percentage of the health bar that should be filled. Vanilla protocol dictates that it should range from 0.0 (empty) to 1.0 (full), but no issues arise apart from graphical artifacts with larger/smaller values. In 1.8.x, values of 0.5 and below will cause the virtual wither to become visible.
- `color`: This is the color that the boss bar itself should be. This is only a feature in 1.9+, in 1.8.x it will do nothing.
- `division`: This is the division mode that the boss bar itself should be. This is only a feature in 1.9+, in 1.8.x it will do nothing.

# Setup

### Registering and unregistering in the client

By calling the `create` method the boss bar will begin to be displayed on the client.

By calling the `destroy` method the boss bar will begin to be displayed on the client.

### Displaying Text

By calling the `update` method packets will be sent to the client to update all changed settings. This should be called after usage of the `setColor`, `setDivision`, `setHealth`, and `setText` methods. The `update` method will only send and flush packets when required, so it is safe to call as much as you'd like.

# Updating the boss bar

### Changing the color

Using the `setColor` method you can modify the color of the boss bar itself. Unfortunately Minecraft does not have full RGB support, so you must use a color present in the `BossBar.Color` enum. This is an enum that belongs to the BossBar interace in the Adventure library - a separate interface from what we use.

This feature only exists on 1.9+. If it is attempted to be updated in 1.8.x, nothing will occur.

### Changing the division

Using the `setDivision` method you can modify the division of the boss bar. Unfortunately Minecraft does not have this fully customizable, so you must use a division present in the `BossBar.Overlay` enum. This is an enum that belongs to the BossBar interace in the Adventure library - a separate interface from what we use.

This feature only exists on 1.9+. If it is attempted to be updated in 1.8.x, nothing will occur.

### Changing the health

Using the `setHealth` method you can modify the health present on the boss bar. A value of 0.0 refers to an empty boss bar and a value of 1.0 refers to a full boss bar.

In 1.9+ the client will accept any value and artifacts will begin to appear at values of 2.13+.

In 1.8.x, the wither used to display the boss bar becomes visible in the value range (0, 0.5]. At a value of 0, the boss bar will break entirely. You can use a value of `0.5001` to display a half-empty bar and you can overflow the health with a value of `99999999` to show an empty bar. Generally artifacts will begin to appear at values of 1.43+.

### Changing the text

Using the `setText` method you can modify the text displayed on the boss bar. This should accept an infinite length of characters on any version.

# Additional 1.8.x Step

If you are including support for 1.8.x in your plugin, you should provide sharkbyte-bossbar with an accurate way of generating entity ids. You can use the `LegacyHandler#setEntityIDProvider` to set an object that implements the EntityIDProvider interface.

If you are on Spigot, my recommendation would be to pass the method built into PacketEvents' SpigotReflectionUtil to this method via a lambda statement. This can be done like this: `LegacyHandler.setEntityIDProvider(SpigotReflectionUtil::generateEntityId);`.

Because 1.8.x does not have a packet dedicated to creating boss bars, we have to generate fake entities within the world to make a boss bar appear. To prevent conflicts with other plugins & other entities, we need to have an entity id that will not be taken up by anything else - which the given EntityIDProvider should provide.

