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

Now you have setting
