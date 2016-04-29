### Getting the tools

In order to create your own font for use with Rbx_CustomFont you are going to need a program created specifically for the project. The easiest way to get this program is download the entire project [here](https://github.com/EgoMoose/Rbx_CustomFont/archive/master.zip) and drag the tools folder onto your desktop.

In order to run this program you are going to need to be able to run the .NET framework that means in its current form these tools are only available to windows users. That being said if there is enough support I will look into either building a python script or moving to mono for future updates.

![example1](http://i.imgur.com/QRukQsp.gif)

### Building a font

Once you have the tools you are of course going to need a font to use. I recommend the site [fontsquirrel](https://www.fontsquirrel.com/) since it provide a lot of free and easy to access fonts. You can use either .otf or .ttf files.

Once you have your font(s), run RbxFontBuilder in the `tools` folder. Select your font file(s) and output directory in the top two boxes, and modify any settings you'd like (although for most purposes the defaults are highly suggested). Make sure to select _all_ files for the font family you're generating. Finally, press generate!

If everything went alright the program should have generated some images and a Lua file which leads to the next and final step of font setup.

_Note: In the current version the tools will pack fonts of the same family into the same atlas. This means if you had times new roman bold, italic, and regular they would all be packed and prepared as one font._

![example2](http://i.imgur.com/QOMDIeK.gif)

### Making the font studio accessible

Luckily we have done all the hard stuff. Now it is just a matter of getting the generated font accessible by the module. The way we do this is by creating a module underneath the Rbx_CustomFont module and naming it the font we just generated. Once you have done that open up the newly created module and inside it paste the contents of the generated Lua file.

At the top of this generated Lua file will be a table of something along the lines of:

```Lua
module.atlases = {
	[1] = "rbxassetid://";
	[2] = "rbxassetid://";
	[3] = "rbxassetid://";
	-- ...
};
```

All you have to do is upload all the images the program generated and put their image asset ids in the same index as the as number in the image's name. You can use Game Image Assets as well, but you'll have to use asset IDs to have the font work in other Games.

So here's an example picture of another font I generated:

![example3](http://i.imgur.com/WtOUGbk.png)

That's it! You can now use this font like any of the other fonts you would use with Rbx_CustomFont.


