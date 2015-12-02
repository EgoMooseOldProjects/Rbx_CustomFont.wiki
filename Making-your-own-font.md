## Video

I have created a video tutorial based on a few requests. 

You can watch it here:

https://www.youtube.com/watch?v=etyje2ly3KU

## Setup

You will need the following prerequisites to build your own font.

#### [Python](https://www.python.org/)

Python is a programming language that is supported on a wide array of systems. You are going to need to install the newest version of python 3.X.X. By having python installed you will be able to run the "atlasPacker.py" file which formats and outputs the fonts for use with the module.

For compatibility purposes please note that at the time of writing this tutorial the newest version of python is 3.5.0 and is confirmed working.

> ##### [Pillow](https://github.com/python-pillow/Pillow)

> As of November 30th 2015 pillow should automatically install when running the the "atlasPacker.py" file. As such this part of the tutorial is now only here for legacy purposes. In other words, unless having problems with pillow you can skip this step.

> Please note, I only own a windows computer so I have never setup pillow manually for any other OS. If you cannot follow along or are having difficulties manually setting up pillow, google is your friend.

> **Steps**

> 1. Find your python directory in windows explorer.
> 2. Open the scripts folder and in the address bar type "cmd".
> 3. In the cmd prompt that opened type "pip install pillow"
> 4. Let it install and complete.

> ![pillow tut](http://i.imgur.com/9plZrcM.gif)

#### [gdx-fontpack](https://github.com/mattdesl/gdx-fontpack)

This is a java based application that takes common font files such as .ttf or .otf and converts them into a sprite sheet. This particular program is useful as it allows multiple sizes of the same font to be rendered simultaneously.

Please note that you need to have [Java](http://www.java.com/en/download/manual.jsp) installed on your computer to use this program. It is very likely you already have Java installed on your computer, but if you don't make sure you get it.

#### Atlas packer

Now if you have not done so already you are going to need the atlasPacker.py file. You can get the single file by right clicking this [link](https://github.com/EgoMoose/Rbx_CustomFont/raw/master/src/python/atlasPacker.py) and clicking "save link as" or you can download the entire repository [here](https://github.com/EgoMoose/Rbx_CustomFont/archive/master.zip).

## Building your font

#### Picking a font

Our first step is to actually select a font. There are many websites that host a wide assortment of fonts, but for the purpose of this tutorial I'm going to suggest [font squirrel](http://www.fontsquirrel.com/) because it is free and easy to use.

[Yellow tail by Astigmatic](http://www.fontsquirrel.com/fonts/yellowtail) is the font I'm going to be using for this tutorial.

#### Rendering your font

Now that we have our selected font we can open up gdx-fontpack and drag the .ttf or .otf file into the white box in the top left of the program. Please be sure to use only one font at a time.

Now, the next thing that you should do is select the font sizes that you are going to render. You may have any amount and combination of font sizes you would like as long as each individual font size can fit onto a single 1024x1024 image. It is my recommendation however that you use the same font sizes in the [FontSize Enum](http://wiki.roblox.com/index.php?title=API:Enum/FontSize). The reason for this recommendation is that by using only the sizes in the Enum you do not need to use the custom property "FontPx" to change the size of your font. Instead you can simply use the built in property "FontSize".

For a quick and easy list of Enum font sizes you can copy/paste these:
```Lua
96, 60, 48, 42, 36, 32, 28, 24, 18, 14, 12, 11, 10, 9, 8
```

Next, you need to make sure there is significant padding between each character in your font. I would suggest at minimum you have a padding of 5 on all sides. If you have shadows on your font make sure you have a even more padding otherwise the shadows might get cut off!

![comparison](http://i.imgur.com/dRM90Wq.png)

The next thing you need to do is make sure that the size is large enough that every character you are rendering is going to fit onto one image. It does not matter how large the image is or what its shape is, just that everything is all on one image.

Once you have completed these steps and are happy with your font switch the format to "XML", give your render files a name, create/select an empty folder where you will save the output to, and then hit save.

#### Formatting for use in studio

The main problem that the render is facing right now is that it might not be in a good format to upload to the site let alone actually use in Rbx_Custom font. Here are some potential reasons:

* The image might be too big or small size wise
* The image might be oddly shaped and cause compression issues when uploaded.
* Roblox studio isn't great at making pixel perfect changes to GUI elements as a result further rendering must be done to compensate.

All the above problems listed above can be easily fixed by using the atlasPacker.py file. Simply place the file in the folder with the rendered fonts and run it. When it's done it will say "Press enter to continue" and create a newly formated .fnt file and one or more images.

![atlaspack tut](http://i.imgur.com/edvQkE2.gif) <p align="center">
  <i>Note: If pillow is not installed it will automatically do so when running atlasPacker.py</i>
</p>

#### Uploading to the website

Great! We're done everything we need to do to get the font ready for use with Rbx_CustomFont. Now all we need to do is upload it to the site and build out font module.

First start by logging in and heading over to the develop tab where you can upload decals. From there start to upload the images that the atlasPacker.py file created. You can change the name of these files but be sure to keep the number on the end. We need that for organizational purposes later on.

Once all the decals are uploaded head over to studio and insert the Rbx_CustomFont module. Underneath the module should be another module titled "TEMPLATE". Copy and paste the template module underneath the Rbx_CustomFont module and rename the newly pasted template whatever your font name is.

Next open up the newly created font module and fill out the data in the top. Here's an example of what mine looks like:
```Lua
--[[
	Font template
	@ Font YELLOWTAIL
	@ Sizes {96, 60, 48, 42, 36, 32, 28, 24, 18, 14, 12, 11, 10, 9, 8}
	@ Author Astigmatic
	@ Link N/A -- This would link to a module uploaded to the website if I wished to do that.
--]]
```

For the atlases table simply keep creating new lines with the next index that corresponds to the order of the atlas images (This is why I told you to keep the numbers when uploading the decals). So for example:

```Lua
local atlases = {
	[1] = "atlas_0 imgId";
	[2] = "atlas_1 imgId";
	[3] = "atlas_2 imgId"
	-- etc, as need be...
};
```

Finally, open up the generated .fnt file in some text editor such as notepad, select all the contents, and copy/paste the text in-between the double square brackets beside the json variable.

You can find my example of Yellowtail [here](https://github.com/EgoMoose/Rbx_CustomFont/blob/master/fonts/Yellowtail.lua).

Congrats you're done!

![done](http://i.imgur.com/dnEWBZd.png)

For information on how to use the Rbx_CustomFont module please read the [API](https://github.com/EgoMoose/Rbx_CustomFont/wiki/API)
