Nach0 Decor is a mod for colony survival that adds decorative blocks to colony survival, the base mod adds types such as slabs, stairs, ramps and more.

The mod by itself will add brick and stone brick variants of each decor type that is contained within the mod, however, this list can be expanded upon!

For ease of access and to guarantee smoothness in operation install the mod in the game directory under `./gamedata/mods/NACH0/Decor/`

On the first launch of the game with the mod installed, the mod will use the `ExampleDecorTypes.json` file found in the mod folder to generate a new file called `DecorTypes.json` in both the mod directory and the savegame directory.

The file created in the savegame directory will be the file that the mod will read from to be able to generate the types, the file that is generated in the mod directory is used for global changes (ignore that file for now)

Once you have loaded into your world you will see a new recipe called the Decor Maker, this is the job where all the decorative types will be made, this works like any normal job with recipes.

There are multiple ways to add more types to the generated list the easiest way is to use the `/decoradd` command, this command is extremely easy to use you find a block that you would like the texture on the decor types, for example, planks, you will want to put planks in your left most inventory slot and type `/decoradd` into the chatbox this will add plank variants of stairs, slabs etc. the game will require a restart after adding types (you can add multiple at once you just won't be able to use them until you restart the world)

You might also want just plank stairs you can then do the same thing but type `/decoradd Stairs` this will add just stair variants of planks you can also do `/decortypes` to get a list of all the types that there are!

Another way to add types is to edit the files, in your savegame located in `./gamedata/savegames/YOURWORLDNAME/` there will be a file called `DecorTypes.json` you can open this file in notepad and edit it, in the file it should look something like this 
`
{
	"_ALL": [
		{
			"name": "bricks",
            "type": "bricks",
            "texture": "bricks"
        },
        {
			"name": "stonebricks",
            "type": "stonebricks",
            "texture": "stonebricks"
        }
	],
	
	
    "Slab": [
    ],
    "VerticalSlab": [
    ],
	
	
	"Stairs": [
    ],
	"StairsCorner": [
    ],
	"StairsCornerInverted": [
    ],
	
	"InvertedStairs": [
    ],
	"InvertedStairsCorner": [
    ],
	"InvertedStairsCornerInverted": [
    ],
	
	
	"Ramp": [
    ],
	"RampCorner": [
    ],
	"RampCornerInverted": [
    ],
	
	"InvertedRamp": [
    ],
	"InvertedRampCorner": [
    ],
	"InvertedRampCornerInverted": [
    ],
	
	
	"QuarterBlock": [
    ],
	"RaisedQuarterBlock": [
    ],
	
	"EdgeBlock": [
    ],
	"RaisedEdgeBlock": [
    ],
	
	"CornerBlock": [
    ],
	"RaisedCornerBlock": [
    ]
}
`

at the top you will find the "_ALL" tag this is the one where you would add to generate varients of all the decorative types, you can add more to any of the tags however it is only recommended that you use this method if you have an understanding of JSON and know how to find components in the games JSON files, in order to add new types you need to give them a name, a parent type and a texture. This method is useful for creating global settings as the mod will use the DecorTypes.json in the mod folder as a base meaning that with new worlds the file in the mod folder, will be copied over for that world.

There is one more component to this mod where you can put your own meshes into the meshes folder found in the mod folder under `./gamedata/meshes/` on the first launch with the new meshes, the new meshes will have whatever is in the `"_ALL"` tag generated of them and their own tag will be added to the savegame's `decortypes.json` as well as added to the `/decortypes` command