The Custom Block Textures feature allow you to add and replace terrain textures in a code-free way.

Inside your mod folder, use the following structure;
               
* Mod.Config
* BlockTextures\
* * Diffuse\
* * * yourauthorname.myawesomeblockkey.png
* * * yourauthorname.myawesomeblockkey_side.png
* * * SomeExistingBlockTextureYourReplacing.png
* * Normal\
* * * yourauthorname.myawesomeblockkey.png
* * * yourauthorname.myawesomeblockkey_side.png
* * * SomeExistingBlockTextureYourReplacing.png

The Diffuse folder houses the coloured textures for the terrain, while the optional Normal folder houses the bump map textures.

Each texture also can optionally have any of the following suffixes: _top, _side or _bottom.
Textures without any suffix will be applied to all sides, while specific suffixes will be applied to that side.

If you don't supply a normal map, the default will be used. Take note of this when replacing existing blocks.

You can also replace vanilla block textures, 'SomeExistingBlockTextureYourReplacing.png' in the above case can refer to any base game block like 'Rock', 'Sand' or 'HardenedResin'

<br/>

# Texture sizes

All vanilla block textures are 146 x 146. They have a 8px border, a 1px blur/bleed/blend/OrSomething and then the inner 128px is the block texture.

![Template](https://i.imgur.com/TBcrtBI.png)

Generally, duplicating the outer edge of the 128px texture out into the 1px something works. It's up to you if you want to draw the texture to fill the whole 146px.

![Example](https://i.imgur.com/Fv8bmPG.png)

Starting with Modder's Gearbox v1.1, we support HD textures and resizing. See [HD Support and The Resizer](https://github.com/pacas00/ModdersGearbox/wiki/HD-Texture-Support-and-the-built-in-Texture-Resizer) for details

# Ore Texture Stages

Ores have a special stages entry list that we now support using the suffix _stageX. X is replaced with a number.

For reference, here is the \<Stages\> entries from CopperOre
> 
		<Stages>
			<Stage>
				<RangeMinimum>300</RangeMinimum>
				<RangeMaximum>599</RangeMaximum>
				<TopTexture>214</TopTexture>
				<SideTexture>214</SideTexture>
				<BottomTexture>214</BottomTexture>
				<GUITexture>214</GUITexture>
			</Stage>
			<Stage>
				<RangeMinimum>0</RangeMinimum>
				<RangeMaximum>299</RangeMaximum>
				<TopTexture>228</TopTexture>
				<SideTexture>228</SideTexture>
				<BottomTexture>228</BottomTexture>
				<GUITexture>228</GUITexture>
			</Stage>
		</Stages>			
> 

In this example, you can see there are two stages. The first stage, 300-599 is referred to by the game as stage 0 (_stage0) and the second stage being second becomes stage 1 (_stage1).

So, if you wanted to replace all three copper ore textures, You'd name the first texture with the most ore on it as CopperOre.png, the second one with a middle amount of ore as CopperOre_stage0.png and finally the third one with the least ore as CopperOre_stage1.png

And with that, launching the game with Modder's Gearbox should present you with custom ores with custom textures.

