The reason I made this library is so that making configs can be easy. Here's an example from my upcoming mod, Portal Dungeons.

First, you need to make a subclass of `ConfigOption`. I may provide default subclasses in the future, but for now, you have to make your own. Since I only use int sliders in the config right now, I only made a ConfigIntOption, which is as follows:

```kt
package net.logandark.portaldungeons.config

import com.google.gson.JsonElement
import com.google.gson.JsonPrimitive
import me.shedaniel.clothconfig2.api.AbstractConfigListEntry
import me.shedaniel.clothconfig2.api.ConfigEntryBuilder
import net.logandark.config.Config.ConfigOption
import net.minecraft.util.Identifier

@Suppress("MemberVisibilityCanBePrivate")
class ConfigIntOption(
	identifier: Identifier,
	category: String,
	defaultValue: Int,
	val minValue: Int,
	val maxValue: Int,
	tweakEntry: (AbstractConfigListEntry<Int>.() -> Unit)? = null
) : ConfigOption<Int>(identifier, category, defaultValue, tweakEntry) {
	override fun makeEntry(entryBuilder: ConfigEntryBuilder): AbstractConfigListEntry<Int> =
		entryBuilder
			.startIntSlider(translationKey, get(), minValue, maxValue)
			.setSaveConsumer(this::set)
			.build()

	override fun serialize(): JsonElement = JsonPrimitive(get())

	override fun deserialize(jsonElement: JsonElement) =
		if (jsonElement is JsonPrimitive && jsonElement.isNumber)
			jsonElement.asInt
		else
			error("Invalid JsonElement to deserialize")
}
```

Let's dissect this a bit:

1. Constructor:
	- The constructor takes all values that the superclass constructor does, and passed it along.
	- It also takes two additional arguments that are specific to int sliders (`min` and `max`).
	
2. `makeEntry`:
	- It creates an int slider to represent this config value.
	- The int slider has its label set to `translationKey`, which is generated based on the config option's identifier.
	- The int slider also has its save consumer set to `this::set`, which will be called with the int slider's value when it is saved, but not if you cancel the config screen.

3. `serialize`:
	- Returns a JSON integer representing this option's value.

4. `deserialize`:
	- Takes in a JSON integer and returns its value as the type of this config option (`Int`).
	- If the passed JsonElement is invalid, it throws an exception, which will cause the option to use the default value specified during construction.

Now that you have your subclass of `ConfigOption`, you can use it in an instance of Config.

I use a subclass to make it look cleaner, and so I can use a proper `object`, so here it is:

```kt
package net.logandark.portaldungeons

import net.logandark.config.Config
import net.logandark.portaldungeons.config.ConfigIntOption

object PortalDungeonsConfig : Config("portal-dungeons.json", 1) {
	val spawnChance = add(
		ConfigIntOption(
			PortalDungeons.identifier("spawn_chance"),
			"spawning",
			25,
			0,
			100,
			null
		) as ConfigOption<Int>
	)

	val roomChance = add(
		ConfigIntOption(
			PortalDungeons.identifier("room_chance"),
			"spawning",
			50,
			0,
			100,
			null
		) as ConfigOption<Int>
	)
}
```

First we create a config that saves and loads from `portal-dungeons.json`, version 1. Then we add two options to it, storing those options as `val`s so our other code can read from them at any time.

(The function `PortalDungeons.identifier("whatever")` basically returns `new Identifier("portal-dungeons", "whatever")`.)

Now all you need to do is load from it in your main entrypoint:

```kt
PortalDungeonsConfig.load()
```

And you're done! Well, you're not completely done, if you want to support Mod Menu then you add an entry point to your `fabric.mod.json` like so (it's in the same `entrypoints` array as your main/client entrypoints):

```json
		"modmenu": [
			{
				"adapter": "kotlin",
				"value": "net.logandark.portaldungeons.ModMenuConfig"
			}
		]
```

And then make your mod menu config class:

```kt
package net.logandark.portaldungeons

import io.github.prospector.modmenu.api.ConfigScreenFactory
import io.github.prospector.modmenu.api.ModMenuApi
import net.minecraft.client.gui.screen.Screen

@Suppress("unused")
class ModMenuConfig : ModMenuApi {
	override fun getModId() = PortalDungeons.modid
	override fun getModConfigScreenFactory(): ConfigScreenFactory<Screen> =
		ConfigScreenFactory(PortalDungeonsConfig::createConfigScreen)
}
```