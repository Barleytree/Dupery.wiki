You can make your own character mod to share with others by following a simple recipe, and ensuring [Dupery](https://steamcommunity.com/sharedfiles/filedetails/?id=2679326313) is listed in the mod requirement.

We'll use the "Print Cassidy" mod (available on the Workshop [here](https://steamcommunity.com/sharedfiles/filedetails/?id=2679412035)) as an example.

![Cassidy example](https://i.imgur.com/IEHVswt.png)

The all of the files used to create the mod are available [here on GitHub](https://github.com/Barleytree/Example-Character-Mod) for reference. Refer to the REAME in that folder for extra help.

First of all, take a look at the files in the [mod folder](https://github.com/Barleytree/Example-Character-Mod/tree/main/mod_folder) (these are what you get when you download Print Cassidy from the Steam Workshop. There are no `.dll`s so it should be easy to see what's going on, but we'll go through each piece now. Before that though, if you're considering making a mod for Oxygen Not Included, you should definitely take a look at [this introductory guide](https://github.com/Cairath/Oxygen-Not-Included-Modding/wiki), to give you an idea of how it all works.

Recipe for making a Cassidy:

- First you'll need a "personalities.json" file containing the name, description, traits and appearance data (more than one personality can be added to this file). **_This file also marks your mod as a Dupery compatible mod (for the purpose of loading anims), so even if you're not creating any dupes, you should add this file (it can be empty)._**

```json
{
  "CASSIDY": {
    "Printable": true,
    "Name": "Cassidy",
    "Description": "This {0} doesn't understand right angles.",
    "Gender": "Female",
    "StressTrait": "UglyCrier",
    "JoyTrait": "BalloonArtist",
    "HeadShape": "3",
    "Eyes": "2",
    "Body": "1"
  }
}
```

*Note that the "Hair" property is missing, this will be a reference to an anim that we'll add in the next step.*

- To add the custom pink hair, a custom anim was used. This requires creating an "anim" folder, containing an "assets" folder, containing a folder named after your anim ("printcassidy_accessories", in this case). This is an anim folder which stores the `.png` `_build.bytes` and `_anim.bytes` files for the unique hairstyle cassidy is sporting. Refer to the [Animations section](https://github.com/Cairath/Oxygen-Not-Included-Modding/wiki/Animations) of the modding guide to learn how to create these. You can also take a look at the source files used to build Cassidy's hair [here](https://github.com/Barleytree/Example-Character-Mod/tree/main/anim_source) (the README in the folder above gives a basic explanation of how the files are compiled). You can now reference the "hair_cassidy" anim ID in the personalities.json:

```json
{
  "CASSIDY": {
    "Printable": true,
    "Name": "Cassidy",
    "Description": "This {0} doesn't understand right angles.",
    "Gender": "Female",
    "StressTrait": "UglyCrier",
    "JoyTrait": "BalloonArtist",
    "HeadShape": "3",
    "Eyes": "2",
    "Hair": "hair_cassidy",
    "Body": "1"
  }
}
```

- The "strings" folder contains localisation files. These are, of course, optional. However, if you don't have an "anim" folder or a "strings" folder, then the game will not recognise your mod and you will not be able to activate it in the mod list. Adding localisation is an easy way around that.

- Finally, the `mod.yaml` and `mod_info.yaml` files contain basic mod information.

That's it! If you have all of those things, and the Dupery mod is installed, then your character mod should work. If you're having trouble, leave a comment on the [Dupery Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=2679326313) or create an issue here on GitHub.