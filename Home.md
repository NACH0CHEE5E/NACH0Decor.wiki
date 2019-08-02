To use the **NACH0Decor** mod you will need to launch the game and start the desired world, after this is done, close the game and navigate into the savegame folder assuming a correct/standard installation this will be in starting in the game's root files _./gamedata/savegame/NAME_ where NAME is the savegame. Once in there you should see a file named _DecorTypes.json_ open it in notepad and navigate to the desired type, for example, you might want to add a new slab so you would want to go to the slab section there should already be an entry like this:
```
"Slab": [
        {
	    "name": "Bricks",
            "type": "bricks",
            "texture": "bricks"
        },
        {
	    "name": "StoneBricks",
            "type": "stonebricks",
            "texture": "stonebricks"
        }
    ],
```
you can add a new type by added a name which can be whatever you want, try to avoid spaces, then next to type this will be the parent type (which is used for recipes) next will be the texture. say for example you want to add a dirt slab the slab entry should look like this
 ```
"Slab": [
        {
	    "name": "Bricks",
            "type": "bricks",
            "texture": "bricks"
        },
        {
	    "name": "StoneBricks",
            "type": "stonebricks",
            "texture": "stonebricks"
        },
        {
	    "name": "Dirt",
            "type": "dirt",
            "texture": "dirt"
        }
    ],
```
the parent type can be changed to whatever you want but it is recomended that you use the same type as the texture for simplisity.
types can also be removed to minimise types loaded into the game this can be done by simply deleting sections i.e.
 ```
"Slab": [
    ],
```
this will make it so that no slabs are generated

once you have added or removed the desired types I recommend copying the contents of the folder into this website https://jsonlint.com/ as it will inform you whether your file is in the correct JSON format

to find textures that you desire easiest way is to navigate back into the gamedata folder and onpen the types.json file, in this file you will be able to see all the types that are in the base game, for example you might find straw and it should look something like this
```
	"straw" : {
		"categories" : [
			"decorative"
		],
		"icon" : "./textures/icons/straw.png",
		"maxStackSize" : 100,
		"onPlaceAudio" : "dirtPlace",
		"onRemoveAudio" : "grassDelete",
		"sideall" : "SELF"
	},
```
the name is "staw" and where it says next to sideall is the texture, if a type ever has SELF like straw does this means that the texture name is the same as the type name
some types may have multiple texture entries like sidey+ and sidex+ these are specific directions y+ is the top and x+ is generally the front these textures will also work.

for modded types, you will have to navigate into the mods folder and locate the type(s) files