## Installing

### Installing python

In order to create fonts we're going to need some python code to prepare our image and the data needed to navigate the image. Python is quite easy to install and can be downloaded from [this](https://www.python.org/) website.

I use Python 3.4.3. You're welcome to try to use any future versions of python but I have no idea if they will work or not and or if pillow will be updated for them.

### Installing pillow

In order for the python code to actually work we're going to need [pillow]() which is is an imaging library for python. This lets the code crop, copy, and create images which is needed when generating a font for Rbx_CustomFont usage.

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