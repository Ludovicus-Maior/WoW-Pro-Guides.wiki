Once you have written your guide... what do you do next?

To view the file in the game, you have to tell the addon that it exists and where to find it.

This is done thru the file called "guides.xml" located in the directory where the new guide belongs.
![image](https://user-images.githubusercontent.com/2212691/193993056-376fe7ba-1d42-4195-9ada-b585368e68a3.png)

Open the guides.xml with a text editor of your choice (I prefer Notebook ++ because it is free and very functional)
and add in your new file to the list and copy your file into the same directory.

![image](https://user-images.githubusercontent.com/2212691/193993495-f25a2ff6-4a1d-4bbc-b7fc-561a87161fe0.png)

just follow the format and insert it alphabetically where it fits in the file.

Also copy your new guide file into the same directory.

Once you have done that, verify that you can see the guide in game.

If the file doesn't appear in game, some basic troubleshooting steps include
* Did you type the name in guides.xml the same as the file name?
* Did you copy the guide file in the same directory as where you edited the guides.xml file?
* Did you are use the directory for the version of the game you are playing, i.e. beta/retail?
* Did you use the directory for the correct faction alliance/neutral/horde?

If all that looks good, you can look in the \\...\World of Warcraft\_xxx_\Logs\FrameXML.log and you may find a clue to why the file didn't load. 
And of course, when all else fails, ask for help :)
