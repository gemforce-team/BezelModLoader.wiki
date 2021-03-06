Bezel expects mods to have certain methods and properties in order to load them. This is dictated by the way flash loads files and by the API.

## For an example refer to [Gemsmith.as](https://github.com/gemforce-team/gemsmith/blob/master/src/Gemsmith/Gemsmith.as)
[REF] are links to lines that implement a mentioned feature.

# Requirements
Your mod **must**:
* Be compiled into an .swf file via `Flex/AIR SDK` (I'm using Flex 4.6.0, AIR 32.0).
* Have its `Document class` (the class that's loaded when the SWF is loaded) extend `MovieClip`. [[REF]](https://github.com/gemforce-team/gemsmith/blob/b0d1b962eaac643feb3a2d78a2266fdc723bf0be/src/Gemsmith/Gemsmith.as#L19)
* Have a public parameterless constructor. That's needed for `flash.display.Loader` to load the SWF. [[REF]](https://github.com/gemforce-team/gemsmith/blob/b0d1b962eaac643feb3a2d78a2266fdc723bf0be/src/Gemsmith/Gemsmith.as#L48)
* Have the following string consts: `VERSION, GAME_VERSION, BEZEL_VERSION, MOD_NAME`. [[REF]](https://github.com/gemforce-team/gemsmith/blob/b0d1b962eaac643feb3a2d78a2266fdc723bf0be/src/Gemsmith/Gemsmith.as#L21)
* Have a `public function bind(modLoader: Object, gameObjects: Object)` method that returns your mod. In it you do your initialization logic and prepare to run. Bezel calls this after the game is initialized and ready to go. [[REF]](https://github.com/gemforce-team/gemsmith/blob/b0d1b962eaac643feb3a2d78a2266fdc723bf0be/src/Gemsmith/Gemsmith.as#L54)
* Have a `public function unload(): void` method that unsubscribes your event listeners and disposes of resources. This method is called by Bezel when reloading mods to make sure that we're not leaving a bunch of duplicate subscribers running code on events. [[REF]](https://github.com/gemforce-team/gemsmith/blob/b0d1b962eaac643feb3a2d78a2266fdc723bf0be/src/Gemsmith/Gemsmith.as#L739)

Your mod **may**:
* Have a `public const COREMOD_VERSION: String` and a `public function loadCoreMod(lattice: Object): void` method if you need to apply coremods (Modifications to the base game's code. Covered in a separate wiki page.)

# Working with Bezel
Below are some features that Bezel provides for you and recommendations on organizing your mod.

## Requesting a logger from Bezel.
This is the preferred method of logging, because this way we keep all logs in one place and Bezel takes care of formatting and timestamping. You'll want to do that in your `bind` method like so: `bezel.getLogger("ModName")`. Bezel tracks the created loggers, so if you request the same one from several places in your code, you'll get the same object. [[REF]](https://github.com/gemforce-team/gemsmith/blob/b0d1b962eaac643feb3a2d78a2266fdc723bf0be/src/Gemsmith/Gemsmith.as#L58)

## Requesting a mod instance from Bezel.
This is useful if you want to have some cross-mod interaction or dependencies. It is done like so: `bezel.getModByName("ModName")`. Returns `null` if no such mod is loaded. [[REF]](https://github.com/gemforce-team/ManaMason/blob/0b7d9f9b51c828f8e889de07de84eb0a90c2f791/src/ManaMason/BuildHelper.as#L29)

## Using Local Store folder to store your data.
This is just a strong recommendation so that we have a standard place to store data along with the game. Please create a folder for your mod so it's neatly organized separately from everything else. [[REF]](https://github.com/gemforce-team/gemsmith/blob/b0d1b962eaac643feb3a2d78a2266fdc723bf0be/src/Gemsmith/Gemsmith.as#L643)

## Subscribing to events.
Bezel provides some events out-of-the-box that trigger based on actions in the game. I suggest defining a `private function addEventListeners(): void` that handles all your subscriptions and a corresponding `private function removeEventListeners(): void` to unsubscribe. [[REF]](https://github.com/gemforce-team/ManaMason/blob/0b7d9f9b51c828f8e889de07de84eb0a90c2f791/src/ManaMason/ManaMason.as#L217)

Refer to [BezelModLoader](https://github.com/gemforce-team/BezelModLoader/blob/863da886f1e9648b775ce18badda7b0b50902094/src/Bezel/Bezel.as#L378) for specific events' `eventArgs`. Referenced is an example of subscribing to keystrokes. [[REF]](https://github.com/gemforce-team/gemsmith/blob/b0d1b962eaac643feb3a2d78a2266fdc723bf0be/src/Gemsmith/Gemsmith.as#L558)

You can also add your own events/hooks by coremodding. (Covered in a separate wiki page.)
