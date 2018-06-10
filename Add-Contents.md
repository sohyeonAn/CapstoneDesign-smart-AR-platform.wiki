# Adding Contents
Describes how to add content. <br/>
Contents refers to the content displayed on the marker when the camera recognizes the marker (ImageTarget).

***
1. Open the `Nodejs \ resource` folder.
2. Upload the contents you want to add to the resource folder.
3. Create a txt file with the same name as the **ImageTarget**
4. Copy and paste the contents of the `Toreta.txt` file in the same folder.
5. `<Representation id =" 1 "mimeType =" video / mp4 "...>` <br/>
`<BaseURL> toreta_vid.mp4 </ BaseURL>` <br/>
In the above format, modify the contents of `<BaseURL>` to the filename of contents. You must also use the extension. <br/>
  `mimeType =" video / .. "`, and `mimeType =" Image / .. "` the file name of the image content. <br/>
6. Run the server and test the ImageTarget as a camera.