In this tutorial, We're going to make our own environment map for telltale games. 

### Reminder: This is a advanced tutorial which mean you may need have great skills with game tool experience (like Unity, Unreal etc). But, Don't worry this instruction will make you understand easier.

For example, let's say, I wanted to make a Windmill map from Minecraft java edition into Minecraft story mode season one. Like a actual model imported from Minecraft. 

## REQUIRED TOOLS
* Mineways 12.12v (Only For Minecraft Story Mode Season One/Two) - Import map from Minecraft java edition and to covert be 3D models. 
* Blender 5.0.1 or Higher - Cleaning up & Optimize the models for better performance in telltale games (THIS IS IMPORTANT)
* Vox Cleaner V3 Blender Addon (Only For Minecraft Story Mode Season One/Two) - Get Free version & Optimize the models. Also can bake textures if necessary. 
* Unity 2021 or Higher - Bake Model's lightmap UVs


***
## Getting a 3D Model from Internet
I wanted to make a windmill model in Minecraft Story Mode, So i look up the Plant Minecraft where free maps can be found, I saw this nice windmill and download the map. The windmill in Minecraft world is saved in my game, it'll ready for mineways be opened.
<img width="835" height="733" alt="m001" src="https://github.com/user-attachments/assets/117f4a4d-1331-4406-b175-57cd39032d5c" />

<img width="1920" height="1009" alt="m002" src="https://github.com/user-attachments/assets/40e8b926-ca6d-4060-a279-bba042857fe5" />

***
## Converting from the map into 3D Model Using Mineways 
Once the windmill map is created, I'm going to open Mineways tool. Click the "Open World" and Choose the world where you want to import (E.g i will pick a world where windmill was there)

<img width="497" height="606" alt="m003" src="https://github.com/user-attachments/assets/de804c64-e0b8-4ae1-9a49-3829e9683527" />

Hold Right click to the ground and then drag it to make it look like pink box.

<img width="493" height="602" alt="m004" src="https://github.com/user-attachments/assets/abd07b68-a6fc-4860-9d79-50d4072c89a7" />

If you're happy with the selected box you choose, let's click the export it. Click "Export for rendering" and save where you want to put. (e.g i created my folder called "Windhill model").

<img width="504" height="606" alt="m005" src="https://github.com/user-attachments/assets/8aac7042-dafc-4f29-acdd-30d5bb27ac03" />

<img width="939" height="530" alt="m006" src="https://github.com/user-attachments/assets/3888a6d7-a995-402e-ba61-a5d96ee9e368" />

Set this Export setting before exporting the map.

<img width="903" height="409" alt="m007" src="https://github.com/user-attachments/assets/9605a9fc-3c77-4b22-a60d-7821caba43bf" />

Your map chosen have successfully be converted into object model. Let's open D3Dmesh editor.

***
## Cleaning up and Optimize the models using blender
Before we move on blender, firstly i have to open D3Dmesh editor because i wanted to find any original telltale model that good replace them by windmill model. Let's say... i found a good one is "obj_buildingEntryStructureForestStageA" Model that i can replace. There is two options, Option A: we will replace the full windmill model one replaces a single original d3dmesh. Option B: We could make a separate parts of windmill model replaces each original d3dmeshes (about 3-4). I would go to Option B. Why? Because i want to make a better performance for in-game without having struggling or look too lagging. So i will extract four original d3dmeshes that i want to replace: "**obj_buildingEntryStructureForestStageA**, **obj_buildingEntryStructureForestStageB**, **obj_blockGlassA** and **obj_obj_wildernessTileGabrielTowerLamps**"

<img width="1159" height="748" alt="m008" src="https://github.com/user-attachments/assets/33437673-5c20-4678-8551-3358ce3460a6" />

Extract & Save the original d3dmeshes into folder as "Mcsm object" i created.

<img width="691" height="489" alt="m009" src="https://github.com/user-attachments/assets/966ebc39-afd8-46de-9212-a694227c586c" />

Now moving on Blender, Import the Windmill model.

<img width="630" height="653" alt="m010" src="https://github.com/user-attachments/assets/22f8aeda-1845-4da6-9f83-decaa7e69c33" />

<img width="595" height="159" alt="m011" src="https://github.com/user-attachments/assets/ec018357-bf68-41d3-9df3-3d1d7ef462df" />

The windmill model has imported, What do i have do with it? We need to clean up and optimize this model. 

<img width="1917" height="1029" alt="m012" src="https://github.com/user-attachments/assets/ddbc0dfc-d6a6-4a61-876e-30471d9f3641" />

In Edit mode, you see how big is model's vertices. The game cannot handle to load up model that too many vertices. We need to reduce the vertices model.

<img width="1917" height="1029" alt="m013" src="https://github.com/user-attachments/assets/45679bba-d8f5-4f48-a6a2-2e9c6986555d" />

Remember i said I'm going to do Option B? We need to split the model into 4 models parts. For example, i want to make window/glass from windmill as model part. In the Edit mode, Hold the Shift and Select Window/glass faces as much as you can. Once you select all window/glass faces. Press P and Click the "Selection", It will created as model part. 

<img width="1552" height="868" alt="m014" src="https://github.com/user-attachments/assets/e4f8a340-6821-4cf6-bf1a-97bf450e04ea" />

<img width="1920" height="1029" alt="m015" src="https://github.com/user-attachments/assets/90480f99-6198-414f-9150-2ee230ceb817" />

I have made 4 model separate parts which is good to replaces four original d3dmeshes i extracted.

<img width="626" height="752" alt="m017_iferror_02" src="https://github.com/user-attachments/assets/5ad75af2-74e9-4551-b059-5128aaf6d3e1" />
<img width="1278" height="637" alt="m017_iferror_01" src="https://github.com/user-attachments/assets/2501d8a5-04fb-4296-9990-94509c981138" />

Note: This is may optional for rename 4 model separate parts like how telltale named models. Its easier to know which model is.

<img width="318" height="104" alt="m017_iferror" src="https://github.com/user-attachments/assets/6366e48d-1ee6-4e45-b21f-5548e1bd7db7" />

**If you're doing MCSM Modding, You must have Vox Cleaner V3 addon installed for Blender 5.0+ or Higher**

Now We're going to bake the textures, Click the "Vox Cleaner" on the top right side. 

<img width="1917" height="1031" alt="m016" src="https://github.com/user-attachments/assets/0e1471cd-bbd3-4346-af16-1f9a3d0d1fc0" />

Before bake the textures, we need setting up normally like this: If you're going to do a larger map model, you need to set this.

<img width="260" height="811" alt="m016_iflargest" src="https://github.com/user-attachments/assets/bd4ee300-38d3-4db8-ba5b-884967ff75b1" />

If you're going to do a smaller map model, you need to set this.

<img width="253" height="808" alt="m016_ifsmallest" src="https://github.com/user-attachments/assets/e128e1bb-e834-4254-b101-a7484dbc7052" />

Now you have setting up, its ready to bake now!

Here's before:

<img width="1125" height="715" alt="m018" src="https://github.com/user-attachments/assets/eda356cb-03e1-4b66-845f-98c9bbd26f80" />

After:

<img width="1064" height="685" alt="m019" src="https://github.com/user-attachments/assets/bf98d76e-5e96-48a3-9d42-b04d32be1e06" />

Looking much better? it also reduces the vertices too, so game can able load up the models! 

Little Problem: If you bake the model, but it give this very low resolution

<img width="770" height="775" alt="m017_ifLowRes" src="https://github.com/user-attachments/assets/ada9f663-433a-402e-a199-17b96ebfd05e" />

try change "Resolution Upscale" up

<img width="240" height="59" alt="m017_ifLowRes_01" src="https://github.com/user-attachments/assets/3dae527d-2038-4229-997e-fb7c332aa0cd" />

Now that's look much better!

<img width="824" height="785" alt="m017_ifLowRes_02" src="https://github.com/user-attachments/assets/d295ca43-ff15-4046-a06c-1dd1bbfbf793" />

Not only it optimized the model, it also bake the texture of model! 

<img width="1505" height="833" alt="m020" src="https://github.com/user-attachments/assets/59820f5e-6bc5-4168-bbb0-3cacdc210758" />

But the thing is I'm not happy with this texture because i need it more margin. So i have to bake different way with added margin (This is optional if you wish to skip this part, but sill kind of important)

<img width="480" height="402" alt="m020_ifnomargin" src="https://github.com/user-attachments/assets/d1198e93-8f38-45fd-a29d-bec094ec91d4" />

In the Shading mode, Create the image texture, i'll be name "windmill_ground_bake_tex" something like that.

<img width="764" height="370" alt="m020_ifnomargin_02" src="https://github.com/user-attachments/assets/db3d301f-1a3e-4998-bbf4-a191505aaace" />

Make sure your render setting is Cycles

<img width="1173" height="751" alt="m020_ifnomargin_03" src="https://github.com/user-attachments/assets/9cbde346-fea4-4e4d-b4a7-f85695c1c2bd" />

Select the image texture you created and set this bake setting before bake button

<img width="1045" height="522" alt="m020_ifnomargin_04" src="https://github.com/user-attachments/assets/48203e96-d879-480f-a203-6870ba792e5f" />

Now Press bake button and it gives result like this! i'm very happy with it.

<img width="436" height="464" alt="m020_ifnomargin_01" src="https://github.com/user-attachments/assets/1954a669-72f3-4a07-8d52-a198925e596b" />

Save it as png somewhere folder. (i saved it in folder where windmill model are stored.)

<img width="600" height="469" alt="m020_ifnomargin_05" src="https://github.com/user-attachments/assets/84f27700-41f2-44c8-84e6-dc4883e1cdb3" />

Now do same thing for upper windmill model (don't do glass and lamps parts, we don't need them).

before export as fbx for unity, I need to create a new second UVs Channels for each models (ground and upper windmills). Why? Because the second UVs channel is for lightmap UVs that we're going to create it.

<img width="1694" height="962" alt="m021" src="https://github.com/user-attachments/assets/e2823d36-97fd-45db-803b-9ec6dfdd2f5b" />

Create the channels like this and leave the name like that.

<img width="316" height="338" alt="m022" src="https://github.com/user-attachments/assets/fd727b37-611c-4d80-a441-4c4e6ceaf0f6" />

Okay now, you can save the models as fbx. (Upper, Ground and Lamps windmill only). And please save the your blender work as .blend just in case if you want back to editing.

<img width="1924" height="1032" alt="m023" src="https://github.com/user-attachments/assets/4620ce6a-c311-46df-b279-0bba54dba41f" />

***
## Generating a lightmap texture for models --- STILL WRITING IN PROGRESS

 
<img width="1915" height="1027" alt="m024" src="https://github.com/user-attachments/assets/a9b10e0e-428d-4242-adbb-5c452ecca5a3" />

<img width="1915" height="1007" alt="m025" src="https://github.com/user-attachments/assets/00bd53ab-a0bd-4a65-a120-acef13c72d92" />

<img width="1925" height="1031" alt="m026" src="https://github.com/user-attachments/assets/2424e31c-d041-4aff-8342-28b40b7a9443" />

<img width="1581" height="813" alt="m027" src="https://github.com/user-attachments/assets/80644aa0-3301-4248-b02c-e5b0d7a4b0c7" />

<img width="567" height="508" alt="m028" src="https://github.com/user-attachments/assets/0c770457-3394-467f-b9d0-1872751e7ee5" />

<img width="606" height="663" alt="m029" src="https://github.com/user-attachments/assets/3224c2c9-7903-47e1-92ba-d7bfb6a03a5f" />

<img width="388" height="567" alt="m030" src="https://github.com/user-attachments/assets/650af179-dcb3-473f-99b7-c63265a13d41" />

<img width="1221" height="1002" alt="m031" src="https://github.com/user-attachments/assets/3992e013-d505-4a94-b43b-e91ef0ce7b26" />

<img width="1912" height="1029" alt="m031_iferror" src="https://github.com/user-attachments/assets/b51bc4eb-a989-4498-b466-2a5ce4075448" />

<img width="1400" height="680" alt="m031_iferror_01" src="https://github.com/user-attachments/assets/d29b6bcf-986d-4dfc-bc9e-26f0654a7f2a" />

<img width="343" height="231" alt="m031_iferror_02" src="https://github.com/user-attachments/assets/17c5b11e-f74e-4375-b242-b8f0bb198ba4" />

<img width="1248" height="748" alt="m032" src="https://github.com/user-attachments/assets/1e35acd0-0caf-4eed-9406-242188ca7b3f" />

<img width="1138" height="709" alt="m033" src="https://github.com/user-attachments/assets/570dabdc-f2a1-49bf-b87f-0488bf360b2e" />

***
## Testing In-game

<img width="1160" height="750" alt="m034" src="https://github.com/user-attachments/assets/8ab808c7-54f4-471f-926d-7723655bb9f7" />

<img width="943" height="525" alt="m035" src="https://github.com/user-attachments/assets/43be5187-1fe6-4df4-af66-fc7235514680" />

<img width="861" height="490" alt="m036" src="https://github.com/user-attachments/assets/5265054e-3b92-4220-88cd-f5a30b627290" />

<img width="1589" height="545" alt="m037" src="https://github.com/user-attachments/assets/bca52772-8e3a-429b-889d-87dc323b1f5e" />

<img width="1490" height="739" alt="m038" src="https://github.com/user-attachments/assets/27c9d5c1-1125-40c0-9dd1-7da74aeb3749"

<img width="1494" height="744" alt="m039" src="https://github.com/user-attachments/assets/b07702c3-f1c1-44ef-8d09-10fa7f30ec0e" />

<img width="1916" height="1025" alt="m040" src="https://github.com/user-attachments/assets/544394df-919b-4342-8c49-c592795cbcc5" />

<img width="853" height="587" alt="m041" src="https://github.com/user-attachments/assets/83cf14da-6b1c-4175-9a47-fadfacec96c7" />

<img width="1499" height="748" alt="m042" src="https://github.com/user-attachments/assets/24d9d265-6af8-4dbd-938e-2979f5c3817a" />

<img width="654" height="490" alt="m043" src="https://github.com/user-attachments/assets/bd61746d-b57c-4a40-ad29-dc03c82d6689" />

<img width="652" height="789" alt="m044" src="https://github.com/user-attachments/assets/4a7592c9-d7b5-4ae8-93bf-d92455a02b51" />
