# Add an ImageTarget
Describes how to add a new ImageTarget. <br/>
You need to pre-add the objects you want to set with ImageTarget to your Vuforia database.

***
1. Select `Assets - Import Package - Custom Package` to import your Vuforia database.
2. Add `Vuforia-Image` to the scene.
3. Select the added ImageTarget and change the `Image Target Behavior` in the Inspector window to the database you imported, and replace the` Image Target` with the object you want.
4. Select the added ImageTarget and add `3D Object-Plane`. <br/>
*You can copy the sub-objects of ImageTarget directly from SampleScene of this program. <br/>
If you have made a copy, skip to step 7 below.
5. Change the name of **Plane to match the name of object stored in Database**
6. Drag `Asset / MyScripts / SelectContentType.cs` to the ImageTarget to add it to the Inspector. <br/>
Or click `Add Component` in the Inspector window to search for and add the file name.
7. Add `Asset / MyScripts / LoadImage.cs` and` StreamingVideo.cs` to Plane in the same way as #6.
