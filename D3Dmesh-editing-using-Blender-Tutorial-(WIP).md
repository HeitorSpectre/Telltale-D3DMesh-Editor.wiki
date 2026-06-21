# Important Read Before Creating Your Own Character Model for Telltale Games

In this tutorial, you will learn how to create your own character for Telltale Games using Blender.
### DISCLAIMER: You may use different 3D software, such as Autodesk Maya, Cinema 4D, etc., but I recommend using Blender 5.0+ because it is free and very useful for modding other games. 

**Table of Contents**

* [Finding Your Desired Character Models on the Internet](https://github.com/HeitorSpectre/Telltale-D3DMesh-Editor/wiki/D3Dmesh-editing-using-Blender-Tutorial-(WIP)#finding-your-desired-character-models-on-the-internet)

* [Choosing Your Favorite Telltale Character for Editing](https://github.com/HeitorSpectre/Telltale-D3DMesh-Editor/wiki/D3Dmesh-editing-using-Blender-Tutorial-(WIP)#choose-your-favorite-telltale-character-for-editing)

* [Setting Up](https://github.com/HeitorSpectre/Telltale-D3DMesh-Editor/wiki/D3Dmesh-editing-using-Blender-Tutorial-(WIP)#setuping-up)
* [Weight Painting](https://github.com/HeitorSpectre/Telltale-D3DMesh-Editor/wiki/D3Dmesh-editing-using-Blender-Tutorial-(WIP)#weight-painting)
* [Testing In-Game](https://github.com/HeitorSpectre/Telltale-D3DMesh-Editor/wiki/D3Dmesh-editing-using-Blender-Tutorial-(WIP)#testing-in-game)
* [Issues & Error Solutions](https://github.com/HeitorSpectre/Telltale-D3DMesh-Editor/wiki/D3Dmesh-editing-using-Blender-Tutorial-(WIP)#issues--error-solutions)
***
# **Finding Your Desired Character Models on the Internet**

Want to find your favorite character model from a movie, TV show, or video game on the internet? Go for it! For example, let's say I wanted to replace Luke's model from [The Walking Dead: Season Two](https://store.steampowered.com/app/261030/The_Walking_Dead_Season_Two/) with Richter's model from [Super Smash Bros. Ultimate](https://www.nintendo.com/pt-br/store/products/super-smash-bros-ultimate-switch/?srsltid=AfmBOoqVtUyN993hiZN1fPWiK37yc2RpZYzwNpnMvi4ItTFa45b0ZLT_). To do this, I would visit the [Models Resource](https://models.spriters-resource.com/) website and download the Richter model.

<img width="1005" height="730" alt="001" src="https://github.com/user-attachments/assets/55f8f5f7-be55-4f74-82bb-c05624f2c062" />

After downloading the ZIP file, I will extract it. Next, I will extract Luke's model from [The Walking Dead: Season Two](https://store.steampowered.com/app/261030/The_Walking_Dead_Season_Two/) using [Telltale D3DMesh Editor](https://github.com/HeitorSpectre/Telltale-D3DMesh-Editor).

***


# **Choose Your Favorite Telltale Character for Editing**

I wanted to get the Luke model exported from the game. How do I do that? It's simple! Open [Telltale D3DMesh Editor](https://github.com/HeitorSpectre/Telltale-D3DMesh-Editor), which was created by Heitor. You can download the latest version of the tool from this [link](https://github.com/HeitorSpectre/Telltale-D3DMesh-Editor/releases)! There are two options for finding a d3dmesh. On the left side, "Open Folder..." allows you to open a folder that contains d3dmesh, d3dtx, and skl files. You can select the folder where the model is located, and the model will appear in the viewer on the right side. You need to extract the ttarch files (...txmesh.ttarch) and (...data.ttarch) from the game into your created folder. OR You can open the archive by clicking "Open Archive...". This lets you extract the ttarch files and load them immediately. (However, it can take about 5–10 minutes to extract them.) What am I doing? I want to open an archive!

<img width="698" height="303" alt="002" src="https://github.com/user-attachments/assets/93002a48-2a94-4761-b9bb-d0d614467063" />

I’m going to open these two ttarch files: WalkingDead_pc_WalkingDead201_data and WalkingDead_pc_WalkingDead201_txmesh. But how do we know that they contain d3dmeshes and d3dtx files? Well, this is something you need to understand when working with ttarch files: "_txmesh" is the archive that stores textures (d3dtx) and models (d3dmeshes), and "_data" is the archive that stores prop files, landb files, lua files, and skeleton bones (skl). But we’re only looking for skeleton bones (skl), right? Now select these two files and open them.

<img width="1196" height="669" alt="003" src="https://github.com/user-attachments/assets/f1daa11e-0c35-4d6e-b6a4-e0864fd8a374" />

After it extracts the models inside the editor tool, every model from the game will be displayed. There are so many models that you can see what they look like! Now I want to find Luke's model. Go to the Search Files bar on the left side and search for "luke".

<img width="1156" height="747" alt="004" src="https://github.com/user-attachments/assets/d5d306d2-1df8-48fa-a4fe-28a332bc7696" />

And... there it is! You may notice that Luke's models are separated and that there are different versions of them. It's because the models change during events in the game. So, I want to export it as a GLTF file. Select "Extract Selected..." from the top bar.

<img width="1161" height="751" alt="005" src="https://github.com/user-attachments/assets/1a371a93-f8cb-4648-b8b6-f4c8a2e57e82" />

OR if you wish to combine all the model parts, you can! Click "Combine Parts" on the bottom bar. It will automatically combine the character/object model parts into a single model.

<img width="1156" height="749" alt="006" src="https://github.com/user-attachments/assets/7a36f9b2-1389-4a98-8afd-a392856da942" />

And look! Luke’s model already has the torso part back! I want to extract this combined model.

<img width="1164" height="750" alt="007" src="https://github.com/user-attachments/assets/f6b8d1a7-baae-408c-997c-c6324a230488" />

I will create my own folder where I want to store the extracted models. I named it "luke" and clicked it, then selected "Select Folder". It will convert the model/combined model you selected into a GLTF file.

<img width="1199" height="672" alt="008" src="https://github.com/user-attachments/assets/e97ca7be-2f3c-4a92-8e9d-4bbb61901cdf" />


There! Now you have a model and armature as a GLTF file, ready to be opened in Blender or any other 3D software!
***
# **Setuping Up**

Now, we have Richter's model and Luke's model is ready to open them up in a blender. First import both the models

<img width="856" height="745" alt="009" src="https://github.com/user-attachments/assets/05363960-60ec-4088-bfd5-792bb555973f" />
<img width="1167" height="787" alt="010" src="https://github.com/user-attachments/assets/12393801-573d-4560-b5de-f9884477de90" />

**Note: the settings from the left side doesn't matter, you don't have to worry about it.**

Now you noticed that Richter’s model is smaller. So we need to scale him up. 

<img width="1008" height="765" alt="011" src="https://github.com/user-attachments/assets/bde4aab0-9a80-4776-b082-c12180913a28" />

Before doing that, If the custom model (Richter’s Model) has armature and bones then this is good because you can rename their skeleton bones with the skeleton bones from telltale games that are able to read skeletons. First I want to select any model part. If named bones appear in their vertex groups then we don't have to use a weight painting tool! But if your model doesn't have bones appearing in their vertex groups, you're going to have to use weight painting unfortunately.

<img width="1193" height="679" alt="012" src="https://github.com/user-attachments/assets/986d8713-6e6f-45db-a66d-1850ed519c54" />

Now I want to delete Richter’s armature since he already has named bones ready to go.

<img width="842" height="735" alt="013" src="https://github.com/user-attachments/assets/8968a8dd-4a03-4146-8db0-7f7a32e806af" />

Richter’s armature is deleted, but their model base ending up changes scale as bigger, So we’re going to have to rescale to make sure he is the right scale as the original telltale character scale.

<img width="1145" height="514" alt="014" src="https://github.com/user-attachments/assets/e95960b1-b641-45d4-99af-19d800994205" />

After you rescaled the Richter’s model. He looks as good as the original telltale character scale. Before we parent them to armature, first you must apply all transforms to every richter’s model parts. Why? Because this is important you have to. If you don’t apply all transforms, the d3dmesh tool would likely automatically convert Richter’s model to an incorrect scale (Smaller or bigger) as edited d3dmesh and ending up glitched. So please always apply all transforms of your model parts every time after you rescaled. 

<img width="1193" height="672" alt="015" src="https://github.com/user-attachments/assets/d255123f-b5ac-40d8-b70a-8de9a27bb200" />

Once you applied all transforms. Now it's ready to parent between Luke’s armature and Richter’s models. First Select the Luke’s armature, then hold Ctrl and select Richter’s model parts. Press Ctrl + P and Click Armature Deform with empty groups

<img width="1303" height="676" alt="016" src="https://github.com/user-attachments/assets/765e40fd-e0ae-4bed-902e-37654f98a828" />
<img width="1197" height="614" alt="017" src="https://github.com/user-attachments/assets/78ddcd83-87e4-4aec-9918-b4ad8e4f3ffb" />
 Your model is now parented with Luke’s armature, it should be like this. (you can may hide Luke’s combine model)

After model & armature got parented, we are doing the last part before exporting as gltf. The last part is we’re going to rename every bone Richter has. Moving on Weight painting!
***
# **Weight Painting**

Now we’re going to weight painting mode, first select any model parts, and then go the weight paint mode

<img width="980" height="602" alt="018" src="https://github.com/user-attachments/assets/ec49080d-8ecf-4d5d-9d4f-9bbf49703ebe" />

When you’re entering weight paint mode, but there is something you may notice on the right side, You see their vertex groups have surprising telltale skeleton bones names that appear along with Richter’s Original bones? This is because you parent Luke’s armature with Richter models, so the telltale skeleton bones from Luke's armature will be copied and transferred to every Richter model parts! 

<img width="1199" height="638" alt="019" src="https://github.com/user-attachments/assets/5bbebba8-8832-467a-a187-d7ad1fa9dd0d" />

Now it's time to rename original bones! I will try to select the “Head” from Richter Original bones in vertex groups and you see Head was already weight painted. Now i want to rename it as the telltale bone name, thel telltale bone name is “head”. So rename From “Head” to “head”. 

<img width="1196" height="671" alt="020" src="https://github.com/user-attachments/assets/2b7259bc-dc67-4508-bf44-640c456ebfd1" />

After this is renamed, let's pose the head to see if it works.

<img width="1173" height="732" alt="021" src="https://github.com/user-attachments/assets/2d5b5184-1827-4f83-990d-65ccc0fdfb7c" />

It worked! Now… i want you to try rename every Richter’s original bones name to telltale bones name.

NOTE: when renamed one of his bones, “Head” to “head”, but it’s written as “head.001” instead. Why is that happening? That's because the original telltale bone name “head” has already appeared in their vertex groups. So we need to remove the original telltale bone.

<img width="477" height="211" alt="022" src="https://github.com/user-attachments/assets/9ffac671-0855-4daa-a33b-00c88441a3f2" />
<img width="450" height="194" alt="023" src="https://github.com/user-attachments/assets/7fa59744-4498-4452-99ca-1adb22d6a969" />

Once it's removed, you can rename from “head.001” to “head” again. So it will work. (Please always check your character model’s vertex groups, and make sure that isn’t “.001”, otherwise the tool would confuse where to find the original telltale bones.)

<img width="820" height="816" alt="024" src="https://github.com/user-attachments/assets/2ac912de-0073-41e9-958c-854c02e14170" />

Now, I've renamed every one of their bones. He is now ready to be exported as d3dmesh!
Select the Luke's armature and Richter’s model parts and export it as a gltf file.

<img width="1920" height="1029" alt="025" src="https://github.com/user-attachments/assets/c11d66de-6b55-4bd6-8855-4277bc5633e1" />

Before exporting the model, please tick this “Selected Objects” because you are supposed to select only the armature and model parts you want to export as.

<img width="829" height="685" alt="026" src="https://github.com/user-attachments/assets/1168e965-e3c9-45ad-be30-11ad0ad0d4da" />

Your model has been exported as gltf, Let’s head back to the D3Dmesh editor.
***
# **Testing In-Game**

Go open the folder where did you extracted the ttarches before (i have extracted Walking Dead Season Two txmesh & data), find the Luke again. First Click the luke’s model, and then Click the “Reimport selected”.

<img width="1162" height="748" alt="027" src="https://github.com/user-attachments/assets/ae66eff2-be32-4ffb-8bed-a5cc8f6858d5" />

Import the gltf where you exported before.

<img width="943" height="534" alt="028" src="https://github.com/user-attachments/assets/80dfe4c0-6bec-484c-b310-017f7c9aa24a" />

Create the folder where you want to save it as edited d3dmesh, I’m going to name it “Richter Replaces Luke” and click the “Select Folder”. 

<img width="942" height="534" alt="029" src="https://github.com/user-attachments/assets/50a58dc8-d7ac-40d0-973a-e36fdd18ac71" />

Now the new d3dmesh has created the same name as Telltale's model (sk54_luke_body). It also automatically created your textures as D3Dtxs! 

<img width="693" height="554" alt="030" src="https://github.com/user-attachments/assets/889affa8-fcf8-4d4d-9693-6b4464a7f56f" />

Now, copy these files into your telltale games’s archives folder (Archieves or Pack)

<img width="674" height="309" alt="031" src="https://github.com/user-attachments/assets/3eb0838f-3a73-42bd-8314-374c9918cc8b" />

And…. Here's the result!

<img width="1348" height="756" alt="Screenshot 2026-06-07 174312" src="https://github.com/user-attachments/assets/0d1201fe-87e3-4faf-ad08-510975ddaec6" />
<img width="1346" height="753" alt="Screenshot 2026-06-07 174352" src="https://github.com/user-attachments/assets/0823414e-98ac-44aa-bed1-d5bf4767fbea" />

***
# **Issues & Error Solutions**

If you having issues or error with D3Dmesh editor, Don't worry! I'm here to help you what's the problem with it!

## ISSUE 1: Cannot reslove GLB joints(S) to telltale bones hashes

If you tried reimport your edited model gtlf and got error message like this, It's look like you haven't painted weights some missing parts on model

<img width="429" height="244" alt="ERROR1" src="https://github.com/user-attachments/assets/160a11a5-6b6a-4779-b2f3-c611be63dae2" />

So How to find the problem in model? To do this solution, Go back your blender file and move your armature to further (do Pervis or spine1)
if you spot some parts aren't painted, fix it!

For example: Uh oh! It look like my model apron part haven't have painted weights! (This is how i got my first issue). Let's paint this model to your chosen bones.
<img width="833" height="584" alt="ERROR2" src="https://github.com/user-attachments/assets/3caa3051-bba8-4900-bd16-734b79164099" />

Hope this should solve your issue!

***
## ISSUE 2: The model is inverted/flipped normal 

If your model look like inside out like this, that's because its inverted/flipped normal of your model by mistake.

<img width="938" height="869" alt="2ERROR_1" src="https://github.com/user-attachments/assets/9ff18754-88b1-44a3-b4c4-8355b70d667d" />

To do this solution, return to your blender work. Its seem you model looks fine in 3D viewer but there something missing you must turn on always... 

<img width="1618" height="960" alt="2ERROR_2" src="https://github.com/user-attachments/assets/cbd9a05f-0f56-4bf5-8d73-719a8bbf5f27" />

Go to Viewport mode and Tick the "Backface Culling" box.

<img width="1253" height="870" alt="2ERROR_3" src="https://github.com/user-attachments/assets/6f870ab1-bc59-4b84-a911-e3ac6aaad9b7" />

You see how this model is flipped normal just like in-game? It's really important to turn on backface culling in viewport if you're modding the games before export back to gltf.

<img width="647" height="759" alt="2ERROR_4" src="https://github.com/user-attachments/assets/1fafcd4a-b10a-49f0-af12-8e449a61263a" />

Go to Edit Mode (TAB) and Select all models and Press Shift + N to recalculate the normal of models. If some part is still inside out, Tick the "Inside" box

<img width="1092" height="815" alt="2ERROR_5" src="https://github.com/user-attachments/assets/137a3547-b823-49e9-a576-c6446d1e68d1" />

Now your model looking good! but we still not yet.

<img width="759" height="822" alt="2ERROR_6" src="https://github.com/user-attachments/assets/94597386-ca93-4020-81fe-0fcee919b7ae" />

Some of faces are not normal recalculated properly, please select these faces and then do Shift + N again (and Tick the "Inside" box if its still inside out)

<img width="785" height="855" alt="2ERROR_7" src="https://github.com/user-attachments/assets/7106c457-1865-4adc-8af7-66d6a82d882e" />

Now you recalculated normal everything in model, Let's export it back to gltf and do editor normally!

<img width="965" height="839" alt="2ERROR_8" src="https://github.com/user-attachments/assets/06b438ad-eb9e-40d3-9bfe-37d462653654" />

The model is fixed!

***
## ISSUE 3: Fixing A-pose character model if telltale's original armature is T-pose
When i was making Medic (From Team Fortress 2) model replaces carlos in TWD S2, but there something i have noticed is that character's model is A-pose

<img width="986" height="888" alt="apose_error1" src="https://github.com/user-attachments/assets/4b07ff15-8226-48a2-ba50-ad8b24fc29e2" />

to do this solution, before parent the armature, repose Carlos's armature as a-pose match as character model, then parent model and Carlos's armature as normally, I'm going to renaming 3 bones (shoulder, arm and elbow) as telltale bones names as testing. (note: look how character's arm is changed after renamed bones, we're going to fix that)

<img width="1372" height="853" alt="apose_error2" src="https://github.com/user-attachments/assets/1557c76b-12f1-4df6-8305-ce28bd652afb" />

After renamed bones, Go to Pose mode, on the tab, go to Pose -> Apply -> Click the "Apply Pose as Rest Pose"

<img width="1003" height="870" alt="apose_error3" src="https://github.com/user-attachments/assets/9108cef1-3e05-4f51-89e6-a9279420ec4a" />

There! Its rested character's model arm to original position! Now you can do same thing to other arm.

<img width="586" height="827" alt="apose_error4" src="https://github.com/user-attachments/assets/e023ee23-d83f-49d8-8809-bb06a8143721" />

<img width="813" height="798" alt="apose_error5" src="https://github.com/user-attachments/assets/bb68e813-7480-4386-9bd6-ff664dfe81b6" />
