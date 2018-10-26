The Custom Block Textures feature allow you to add and replace terrain textures in a code-free way.

Inside your mod folder, use the following stucture
               
* Mod.Config
* BlockTextures\
* * Diffuse\
* * * yourauthorname.myawesomeblockkey.png
* * * yourauthorname.myawesomeblockkey_side.png
* * * SomeExistingBlockYourReplacing.png
* * Normal\
* * * yourauthorname.myawesomeblockkey.png
* * * yourauthorname.myawesomeblockkey_side.png
* * * SomeExistingBlockYourReplacing.png

The Diffuse folder houses the coloured textures for the terrain, while the optional Normal folder houses the bump map textures.

Each texture also can optionally have any of the following suffixes: _top, _side or _bottom.
Textures without any suffix will be applied to all sides, while specific suffixes will be applied to that side.

If you don't supply a normal map, the default will be used. Take note of this when replacing existing blocks.


<br/>

# Texture sizes

All block textures are 146 x 146. They have a 8px border, a 1px blur/bleed/blend/OrSomething and then the inner 128px is the block texture.

![Template](https://i.imgur.com/TBcrtBI.png)

Generally, duplicating the outer edge of the 128px texture out into the 1px something works. It's up to you if you want to draw the texture to fill the whole 146px.

![Example](https://i.imgur.com/Fv8bmPG.png)
