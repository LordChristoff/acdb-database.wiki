# NOTE THIS IS ONLY CLIENT SIDE
Warcraft's systems to not allow for broadcasting such files over TRP and only you can see it. 

***

# One | Folder

Make a folder in the `World of Warcraft\_retail_\Interface\AddOns` folder called 'CustomTRPArt' or whatever you feel like. 

# Two | Image

Find the image you want, make sure it's not to big as it has to fit proportions for a power-of-two dimension, so: 

128x128, 256x256, 512x512, 1024x1024, 512x256 (for banner) or 512x128 (for banner). 

You can convert an image size [HERE](https://www.iloveimg.com/resize-image)

# Three | Convert

You need to convert the image into a BLP, a converter can be found [HERE](https://blp-convert.haaxor1689.dev/)

Make sure the Alpha size is 8 with DXT5 for formatting. 

# Four | Toc file

In the 'CustomTRPArt' folder you created, you need to make a 'toc' file with the following information:

Interface: 16001
Title: CustomTRPArt

<img width="197" height="80" alt="toc" src="https://github.com/user-attachments/assets/4b0adcfe-c52e-4410-aa5a-23a2aa8e1421" />

Easiest way is to open notepad, making sure you have the correct information (like in the image) and save it as a .toc file within the 'CustomTRPArt' folder. 

**Note, if it's not a **.toc** file or **TOC file** type it will not work.**  

(note, the tile should match the title of the file and the Interface number should match WoW's current build)

You can use command `/run print(GetBuildInfo())` to get the wow build info. It will be the last 5 digits of the string it gives you. 

# Five | Add the converted image

Add the converted .blp image into the folder made, which in this case is 'CustomTRPArt' folder within the 'Addons' folder. 

# Six | Add to TRP

To add to TRP3 'About', use the string `{p:c}{img:Interface\AddOns\CustomTRPArt\[filenamehere]:160:160}{/p}` Within the editor, replacing the [filenamehere] with the name of the file in the folder, do not include the brackets or file extention. 

# Final notes

If you find the image isn't loading, it could be a mismatch in names or the correct build version isn't in the .toc file. To check, you can go to the addons menu and see if the 'CustomTRPARt' (or whatever you called it) is incompatible or not, if it is not compatible you've probably got the wrong build number. 

