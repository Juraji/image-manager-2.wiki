# Installation Guides

> Oracle screwed a lot of developers (and users) over by requiring a licence/login for it's Java 8+ implementations.
> I have edited the how-to for OpenJDK, it's the same, just maintained and supported by a community.
> Also easier install! For those who know: The required OpenJFX components are packaged for Windows, Linux and mac! 

### General requirements
* [Java 8 (JRE)](https://www.java.com/nl/download/java)
* [Google Chrome](https://www.google.com/chrome/)
* The latest [Image Manager JAR](https://github.com/Juraji/image-manager-2/releases)

## Windows
1. Place the Image Manager 2 JAR file in a safe location.  
_Note that it will spawn some files in the same directory, like data storage and logs_.
2. Double-click the Image Manager 2 JAR and wait a minute for the program to start.  
_Note that the first start of Image Manager 2 will take a few seconds as it initializes a new environment. Next time it will be faster._

Enjoy Image Manager 2!

## MacOSX
Todo

## Linux
For now I only have the install guide for Ubuntu/apt based linux. _Since I don't have any real experience with other linux distributions._

### Ubuntu

__Installing Java:__
1. Open the terminal with `ctrl+alt+T` or search for `Terminal` in the app drawer.
2. Issue the command `$ sudo apt install openjdk-11-jre`.
3. Accept the installation and wait for a blip for the installation to finish

Great, Java 11 is now installed and ready to go.

__Running Image Manager:__

1. Place the Image Manager 2 JAR file in a safe location.  
_Note that it will spawn some files in the same directory, like data storage and logs_.
2. Right-click the JAR file and select `Properties`.
3. In the pop-up window, select the tab `Permissions` and tick the checkbox before `Allow executing file as program`.
4. Close the properties window.
5. Double-click the Image Manager 2 JAR and wait a minute for the program to start.  
_Note that the first start of Image Manager 2 will take a few seconds as it initializes a new environment. Next time it will be faster._

Enjoy Image Manager 2!
