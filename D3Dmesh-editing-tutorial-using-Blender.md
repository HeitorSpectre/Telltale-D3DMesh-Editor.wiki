# Important Read Before Creating Your Own Character Model for Telltale Games

In this tutorial, you will learn how to create your own character for Telltale Games using Blender.
### DISCLAIMER: You may use different 3D software, such as Autodesk Maya, Cinema 4D, etc., but I recommend using Blender 5.0+ because it is free and very useful for modding other games. 

**Table of Contents**

* Finding Your Desired Character Models on the Internet 

* Choosing Your Favorite Telltale Character for Editing 

* Setting Up 

* Weight Painting 

* Testing In-Game 

* Issues & Error Solutions 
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

<img width="1108" height="716" alt="004" src="https://github.com/user-attachments/assets/6cf53db0-6119-4fcd-9c28-096e115f65f3" />

And... there it is! You may notice that Luke's models are separated and that there are different versions of them. It's because the models change during events in the game. So, I want to export it as a GLTF file. Select "Extract Selected..." from the top bar.

<img width="1073" height="697" alt="005" src="https://github.com/user-attachments/assets/cfdc6ce5-2d2c-4417-956d-028eabfa2dad" />

OR if you wish to combine all the model parts, you can! Click "Combine Parts" on the top bar. It will automatically combine the character/object model parts into a single model.

<img width="1082" height="697" alt="006" src="https://github.com/user-attachments/assets/e11c2e98-fd5d-4d96-8b75-056ba38b9e0a" />

And look! Luke’s model already has the torso part back! I want to extract this combined model.

<img width="1104" height="709" alt="007" src="https://github.com/user-attachments/assets/4d8b0ae5-b550-41cf-b004-165599131156" />

I will create my own folder where I want to store the extracted models. I named it "luke" and clicked it, then selected "Select Folder". It will convert the model/combined model you selected into a GLTF file.

<img width="1199" height="672" alt="008" src="https://github.com/user-attachments/assets/e97ca7be-2f3c-4a92-8e9d-4bbb61901cdf" />


There! Now you have a model and armature as a GLTF file, ready to be opened in Blender or any other 3D software!
***
# **Setuping Up**

Now, we have Richter's model and Luke's model is ready to open them up in a blender. First import both the models

<img width="856" height="745" alt="009" src="https://github.com/user-attachments/assets/05363960-60ec-4088-bfd5-792bb555973f" />
<img width="1167" height="787" alt="010" src="https://github.com/user-attachments/assets/12393801-573d-4560-b5de-f9884477de90" />
 ## Note: the settings from the left side doesn't matter, you don't have to worry about it.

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

It worked! Now… i want you to try rename every Richter’s original bones name to telltale bones name...
***
# **Testing In-Game**
***
# **Issues & Error Solutions**
