To use the **NACH0Decor** mod you will have to navigate into the mod folder assuming a correct/standard installation this will be in _./gamedata/mods/NACH0/Decor/_ starting in the game files. Once in there you should see a file named _DecorTypes.json_ open it in notepad and navigate to the desired type for example you might want to add a new slab so you would want to go to the slab section
```
"Slab": [
        {
            "type": "bricks",
            "texture": "bricks"
        },
        {
            "type": "stonebricks",
            "texture": "stonebricks"
        }
    ],
```
you can add a new type but imputing the parent type into the type space and the texture name into the texture space for example
 ```
"Slab": [
        {
            "type": "bricks",
            "texture": "bricks"
        },
        {
            "type": "stonebricks",
            "texture": "stonebricks"
        },
        {
            "type": "dirt",
            "texture": "dirt"
        }
    ],
```
this will add a dirt slab to the game this works for both vanilla and modded items/textures