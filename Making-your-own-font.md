Video tutorial:
http://youtu.be/etyje2ly3KU

## Installing

### Installing python

In order to create fonts we're going to need some python code to prepare our image and the data needed to navigate the image. Python is quite easy to install and can be downloaded from [this](https://www.python.org/) website.

I use Python 3.4.3. You're welcome to try to use any future versions of python but I have no idea if they will work or not and or if pillow will be updated for them.

### Installing pillow

In order for the python code to actually work we're going to need [pillow](https://github.com/python-pillow/Pillow) which is is an imaging library for python. This lets the code crop, copy, and create images which is needed when generating a font for Rbx_CustomFont usage.

**Steps:**

I personally have a windows computer so there instructions are written for windows users. If you have a Mac you can try to follow along but in this case google may be your friend.

1. Find the python installation folder and then within that the scripts folder (For me: "C:\Python34\Scripts")
2. Open CMD
3. Type "cd scripts_folder" (so in my case "cd C:\Python34\Scripts")
4. Type "pip install pillow"
5. Let it install
6. Done!

![screenshot](http://i.imgur.com/DGKKAnh.png)

### Installing gdx-fontpack

[gdx-fontpack](https://github.com/mattdesl/gdx-fontpack) is really easy to setup all you need is Java and then you can run the jar file like you would any other program. Regardless most information on dowloading and setup can be found on the gdx-fontpack github page.

## Making a font

### Getting Rbx_Custom font

If you haven't done so already make sure to download this project. It has important files that you will need to build your own font.

You can download it [here](https://github.com/EgoMoose/Rbx_CustomFont/archive/master.zip).

### Rendering the font

The first thing you want to do when making a font is to get a font. One website I can suggest is [fontsquirrel](http://www.fontsquirrel.com/) and it's what I'll be using in this tutorial.

Once you've selected a font and downloaded either a True Type Font (.ttf) or a Open Type Font (.otf) you can open up gdx-fontpack and drag and drop the file into it. [This](http://www.fontsquirrel.com/fonts/yellowtail) is the font I picked.

Now this is a very important step as if you render the font wrong and continue from this point forward it's probably not going to look good. Make sure you follow these "rules" when creating a font.

1. gdx-fontpack supports multiple fonts in the same texture. We do not need that feature. Only one font at a time!
2. Make sure there's a lot of padding! Especially if you have shadows, they will get cut off and look terrible if you don't have enough room. I personally pad 5 pixels on every side but feel free to use as much as you need.
3. You need to get all the text onto a single image. It doesn't matter how big or oddly shaped the image is. It just needs to be on one image, so make sure to set the size accordingly.
4. You can name the font whatever you want but make sure you save it into a new folder by itself.
5. Make sure you use XML as the format.

**A note on sizes:**

My recommendation is to use the default sizes that Roblox currently [uses](http://wiki.roblox.com/index.php?title=API:Enum/FontSize). However, you are free to use whatever sizes you want assuming the size can fit all its characters onto a single 1024x1024 size image. The advantage to using the Roblox default is that the objects you create with that font will be able to work seamlessly with the FontSize property. Otherwise you'll have to use FontPx (which is still available if you pick the default sizes).

![Screenshot](http://i.imgur.com/VBumGJl.png)

Once you've set all that up. Just hit save!

### Preparing for Rbx_CustomFont

As you may or may not know the file in its current format has 1 or 2 problems depending on your gdx-fontpack settings.

1. The image with all the characters on it may be too large to upload to Roblox.
2. If you're familiar with roblox's gui system you'll know it's not the most accurate thing in the world and we need accuracy to place the characters in their current form.

The Python file that was included in this package (called "atlasPacker.py") luckily will solve both these problem for us. Simply place it in the folder you saved all the font rendering stuff to and run it.

If you did it right it'll provide you with some atlases (the amount depends on the font/sizes) and a .fnt file that houses some json data for Rbx_CustomFont to use.

![Screenshot](http://i.imgur.com/pLtceLw.png)

### Final steps!

Yay! You've done all the tricky stuff! Now all you have to do is get it on the site and prepare the module.

**Uploading to the site**

Simply go to the develop tab, then decals and upload the images that the python file created. You can name the files whatever you'd like but keep note of the atlas number as it's important to organize the order so that Rbx_CustomFont can't places the character's correctly.

**Building the template module**

Next hop into studio and create a new module. From there paste in the fontTemplate_Module code. Now all you have to do it fill it out.

For the atlases table simply keep creating new lines with the next index that corresponds to the order of the atlas images. So for example,

```Lua
local atlases = {
	[1] = "atlas_0 imgId";
	[2] = "atlas_1 imgId";
	[3] = "atlas_2 imgId"
	-- etc, as need be...
};
```

For the json string simply open up the generated .fnt file with notepad or some text editor. Select all of its contents and then paste it in between the two square brackets.

Finally be sure to fill out the information at the top. Make sure to give credit to the actual creator of the font! The link portion is there to allow you to post a link to a model where you might upload this module if you choose to do so.

![Screenshot](http://i.imgur.com/wyX5ODo.png)

## Final product!

From there we place the font template module underneath the Rbx_CustomFont module and then it can be used!

![Screenshot](http://i.imgur.com/GR3LshG.png)