# Instructions

These are instructions on how to use the Dupery mod to customise the pool of duplicants available in Oxygen Not Included. See the Steam Workshop page for more info.

## How do I do stuff?

You can customise the pool of printable duplicants by editing the **.json** files in the mod's folder. You must start the game
once with the mod enabled for the these files to be created. At this point, you can navigate to your Duper mod folder at `C:\Users\<user>\Documents\Klei\OxygenNotIncluded\mods\Steam` (or wherever it is on your computer) and you should see a collection of files like this:

![Files in the mod folder](https://i.imgur.com/KytNusU.png)

The ones we care about are `PERSONALITIES.json` and `OVERRIDE_PERSONALITIES.json`. There may be others you want to edit, but they will be explained at the end. If you haven't got your file extensions enabled in Windows, you will not see the **.json** extension. That's OK, you can still edit them with any text editor.

Editing the file requires at least the most basic understanding of the JSON file format, since any syntax errors in the files will stop the mod from working. However, if you copy directly from the examples below, you should be OK. Refer to this [guide](https://www.w3schools.com/js/js_json_intro.asp) if you need help understanding anything. Each file is described in detail shortly. But first, a word about printing.

## The duplicant pool

Dupery changes affect the pool of printable duplicants (i.e. those that show up in the Printing Pod every 3 days, or when starting a new colony) which the game generates every time it starts up. This means that any new duplicants that you add, or changes you make to existing duplicants, will be fully compatible with existing saved games.

However, it is not possible to alter the appearance or traits of *saved* duplicants with this mod. Once a duplicant is printed, its properties are locked in and will not change. The same goes for custom duplicants printed with this mod; even if you disable the mod after printing them, their custom appearance and traits will remain (with the exception of any modded accessories not available in vanilla).

In short, installing or uninstalling this mod will have *zero affect* on saved games. This can generally be considered a good thing.

## The JSON files

## `PERSONALITIES.json`

Use this to define your own custom duplicants. This must be a JSON key/value map with *unique* keys for each personality. Every personality is also a map of keys and values associated with specific properties.

*Remember to add commas (,) after each line in the in the personality, and after each personality block!*

e.g.

```json
{
  "DRACULA": {
    "Name": "Dracula",
    "Description": "This is the description for {0}.",
    "Gender": "Male",
    "StressTrait": "UglyCrier",
    "JoyTrait": "SparkleStreaker",
    "HeadShape": 1,
    "Eyes": 5,
    "Hair": 1,
    "Body": 3,
  },
  "CARMILLA": {
    "Name": "Carmilla",
    "Description": "{0} is the name of the duplicant.",
    "Gender": "Female",
    "StressTrait": "Aggressive",
    "JoyTrait": "StickerBomber",
    "HeadShape": 3,
    "Eyes": 2,
    "Hair": 14,
    "Body": 1,
  },
}
```

The example above is the one complete `PERSONALITIES.json`, and cannot have any text before or after the starting `{` and ending `}` characters. But you are free to add any number of custom personalities inside those tags.

Now, we open up the game (changes are only applied when the game starts up), start a new colony, and voila:

![Custom duplicants in the game](https://i.imgur.com/z2SphsG.png)

It may take a few clicks of the "REROLL" button, but you should eventually see your custom duplicants show up along with all of the properties you set for them. Now to talk about those properties:

### Properties

Duplicant personalities are made of a set of properties with fixed IDs (the keys in the key/value map). For example, `Name`, `Description` and `Gender`. You must use the names exactly as they are written here for the personality to be valid, so Capitalising the start of each word is important. Quoting each value in the file is also important for JSON to treat them as strings.

Some properties, like `Name` are flexible and can have any value. Other properties, like `StressTrait` and `JoyTrait` refer to properties in the game and can only have a specific values. Here are all of the possible "joy" and "stress" traits (as of writing), as well as the three possible values for gender:

#### Stress traits:
- **"Aggressive"** In game this is Destructive, makes them break stuff when stressed
- **"StressVomiter"** Vomit when stressed
- **"UglyCrier"** Cry when stressed
- **"BingeEater"** Eat when stressed
- **"Banshee"** Wails uncontrollably when stressed

#### Joy traits:
- **"BalloonArtist"** Make balloons when happy
- **"SparkleStreaker"** Sparkle streaking gives buffs to other duplicants
- **"StickerBomber"** Plant stickers when happy
- **"SuperProductive"** Stronk when happy
- **"HappySinger"** AKA "Yodeler", sings when happy

#### Gender:
- **"Female"**
- **"NB"**
- **"Male"**

The appearance traits `HeadShape`, `Eyes`, `Hair` and `Body` must be numbers within certain ranges, corresponding to the different variants of that accessory. Here's an image showing them all off (credit to Ashotep on Steam for the image including accessories from the "Print Cassidy" and "So Many Dupes" mods):

![All vanilla accessory numbers](https://i.imgur.com/mGkYMfB.png)

*Custom accessories can also be added by other mods, and referred to by their string id.*

The last thing to say is that you do not need to use every property. If left out of the file, missing properties will be filled with a default value. Or, if the `Randomize` toggle is used, a random value. More on that in the next section.


## `OVERRIDE_PERSONALITIES.json`

Use this file to edit the 35 default Oxygen Not included personalities. Lets give Mi-Ma a new description and silly
hairstyle (hairstyle **"5"** is the grey Super Saiyan looking one):

```json
  ...
  "MIMA": {
    "Printable": true,
    "Randomize": false,
    "Description": "This isn't even {0}'s final form!",
    "Hair": 5
  },
  ...
```

And here's the new and improved Mi-Ma in game:

![Modified Mi-Ma](https://i.imgur.com/z7CnnJp.png)

There are two new properties here, lets explain them:

### Printable
The `Printable` property can be toggled between **"true"** and **"false"** to restore or remove the duplicant from the random
selection pool (will not affect duplicants you've already printed, i.e. saved games).

### Randomize
The `Randomize` property can be toggled between **"true"** and **"false"** to activate or disable randomization of this
duplicant's appearance, stress and joy traits. The randomization will occur *each time you load the game* and the changes will persist
until you close the game. Like the `Printable` toggle, will not affect duplicants you've already printed.

Activating `Randomize` on all of the duplicants in the file will give you some whacky results:

![Randomized dupes](https://i.imgur.com/K0cJqrF.png)

One more thing to say about the `Randomize` property is that, while it will override any base properties with random values, it will not randomize any properties you've explicitly declared. So, if you wanted to randomize a duplicant's stress and joy straits, but not their appearance, then you can toggle `Randomize` to **"true"** and then explicitly declare values for `HeadShape`, `Hair`, etc.


## `OVERRIDE.*someModId*.json`

This file works exactly the same as the `OVERRIDE_PERSONALITIES.json` file, except it will contain personalities
that you have imported from other mods. This lets you customise the personalities to your preference.

## `accessory_id_cache.json`

Used to store IDs for accessories imported by other mods. If you have any duplicants in a colony which are using
custom accessories (e.g. hairstyles), then deleting this file may cause them loose their style. Otherwise, you can
ignore this file.

---

## Help, something isn't working!

The first thing to do if something isn't working is to delete any of the `.json` files above which might be causing a
problem. Deleting all the `.json` files will reset the mod to its original state and any custom characters in saves will
not be affected (`accessory_id_cache.json` is a special case, see above).

If the problem is a JSON syntax error, then you may be able to fix it by checking for missing commas,
quotation marks, colons or curly braces in the files. JSON can be annoyingly pedantic with these things.

If you've tried the above and still can't solve the problem, then report it on the mod's [Steam Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=2679326313) or submit an issue here on GitHub.
