# Introduction

In order to get our Style into the game, we need to do two things: Registering the Style into BounceStyles, and providing your models, textures, and animations, which can be done through Style Packs.

## Style Packs

Style Packs are the newest and recommended method of importing your Styles into BounceStyles.

A Style Pack is essentially a Resource Pack; A folder that contains your assets and a file called `styles.json` which will contain all the details of each Style you wish to register with this pack.<br>
The asset structure is the same as a Resource Pack, you should place your assets under `assets/<namespace>/`and the relevant directories (More details on these below)<br>
Style Packs are placed within the `styles` folder inside your Minecraft directory. (The same place your Resource Packs folder is located)<br>
For servers, this is the same, with the directory you run your server in. (The same place your server.properties file is located)

![](https://i.imgur.com/EbRU9vb.png)

## Pack Structure

Structuring your assets is important, as GeckoLib is rather strict with where files are located.

You can use any namespace you like (for example: Minecraft's namespace is `minecraft`, so it's resources fall under `assets/minecraft/`).<br>
By default, BounceStyles assumes your resources use the `bounce_styles` namespace.<br>
If you wish to use your own, you will need to specify this when we get to registering our items.

The important thing to understand about structuring your assets is to follow these rules:

- Make sure your models are inside `assets/<namespace>/geo`
- Make sure your textures are inside `assets/<namespace>/textures`
- Make sure your animations are inside `assets/<namespace>/animations`

![](https://i.imgur.com/IhlKYE5.png)

---

## Registering

Registering your Styles is all done within your `styles.json` file, which you need to have located in the root of your Style Pack, the same place as your `pack.mcmeta` file and `assets` folder.

![](https://i.imgur.com/h6kdS2i.png)

Styles.json is formatted using Json, so I would recommend using a tool such as Notepad++ for editing this file, and using a Json Syntax checker if you are unfamiliar with how Json works.

This particular json file should be a Json Array, containing a Json Object for each of your Styles. Styles made up of pieces for individual equip slots can be registered as one Style, and will be broken down based appropriately assuming you structured your model appropriately with the provided bones, and specify which slots BounceStyles should register for this Style in this Json object.

### Json Example

Here is a basic example of a `style.json` file that registers a single Style that is made up of a Head piece and a Body piece.

```json
[
  {
    "name": "my_style",
    "model_id": "bounce_styles:armor/my_style.geo.json",
    "texture_id": "bounce_styles:armor/my_style.png",
    "animation_id": "bounce_styles:armor/my_style.animation.json",
    "animations": {
      "idle": "idle",
      "walking": "walking",
      "sprinting": "sprinting"
    },
    "slots": [
      "head",
      "body"
    ],
    "hidden_parts": [
      "head"
    ]
  }
]
```
You can regsiter multiple Styles within one Json file with comma separated entries;
```json
[
  {
    "name": "my_style",
    ...
  },
	
  {
    "name": "second_style",
    ...
  },
	
  {
    "name": "yet_another_style",
    ...
  }
]
```

### Json Breakdown

You can use the following list to understand what properties you can specify when adding a new entry to a json;

**(Required)** `name`<br>
This is used as an internal ID for this Style. It will be used as default for missing optional fields, and is used to specify a Human Readable name in lang files.

_(Optional)_ `model_id`<br>
Used to specifically tell BounceStyles which model file to use. Otherwise, it will use `name` and assume the location as follows: `assets/bounce_styles/geo/<name>.geo.json`

_(Optional)_ `texture_id`<br>
Used to specifically tell BounceStyles which texture file to apply to your model. Otherwise, it will use `name` and assume the location as follows: `assets/bounce_styles/textures/<name>.png`

_(Optional)_ `animations`<br>
Used to tell BounceSMP which Animations, from your .animation.json, to associate with particular player states. (More details further below).

_(Optional)_ `animation_id`<br>
Used to specifically tell BounceStyles which animation file to use (If you also specify `animations`). Otherwise, it will use `name` and assume the location as follows: `assets/bounce_styles/animations/<name>.animation.json`

**(Required)** `slots`<br>
A Json Array used to specify which Slots this Style is designed for. BounceStyles will use this to split the model up and display the appropriate bones for each slot.
Accepted Slots are: `head`, `body`, `legs`, and `feet`.

_(Optional)_ `hidden_parts`<br>
A Json Array used to specify Player Model Parts to hide when this piece is equipped.
Available parts include: `head`, `body`, `left_arm`, `right_arm`, `left_leg`, and `right_leg`.

_(Optional)_ `transition_ticks`<br>
Specify how long animation transitions should take between states. (i.e. from Idle to Walking, etc.)

When it comes to animations, there are a couple of states you can assign animations to, as follows;<br>
(Ordered based on Highest to Lowest Priority used by the Animation System)<br>
`sleeping` - When the player is asleep in a bed.<br>
`swimming` - When the player is swimming. (”Sprinting” in water)<br>
`flying` - When the player is Flying with Elytra.<br>
`in_air` - When the player is not on the ground. (Jumping, Falling etc.)<br>
`sneaking` - When the player is sneaking/crouched.<br>
`sprinting` - When the player is sprinting.<br>
`walking` - When the player is walking.<br>
`idle` - When the player is standing still.

***You don't need to define all of these states, only the ones that you wish to apply animations to***.