# Installation Guides

### General requirements
* [Java 8 (JRE)](https://www.java.com/nl/download/java)
* [Google Chrome](https://www.google.com/chrome/)
* The latest [Image Manager JAR](https://github.com/Juraji/image-manager-2/releases)

## Windows
Todo

## MacOSX
Todo

## Linux
For now I only have the install guide for Ubuntu/apt based linux. _Since I don't have any real experience with other linux distributions._

> Oracle screwed a lot of developers (and users) over by requiring a licence/login for it's Java 8+ implementations.
> I have edited the how-to for OpenJDK, it's the same, just maintained and supported by a community.

### Ubuntu

__Installing Java:__
> This is a shortened version of [Digital Ocean's guide](https://www.digitalocean.com/community/tutorials/how-to-install-java-with-apt-on-ubuntu-18-04#installing-the-oracle-jdk).  
> As Oracle's Java 8 is not available in the default application repository for Linux Ubuntu, we'll add a new repository.
> This repository contains only the Java 8 installer, but it will make receiving updates and running Image Manager 2 a lot easier! 

1. Open the terminal with `ctrl+alt+T` or search for `Terminal` in the app drawer.
2. Add the WebUpd8 Java repository with this command: `sudo add-apt-repository ppa:webupd8team/java` and press `Enter`.
3. The terminal will output some information about the application repository it is going to add to your system.  
Press `Enter` to continue.
4. Install Java 8 by entering `sudo apt install oracle-java8-installer` and press `Enter`.
5. Accept the agreements as they pop up within the terminal. This is down by selecting the `<OK>` button and pressing `Enter`.
6. Wait while the application is installing. This will only take a minute, depending in the speed of your internet connection and PC.

Great, Java 8 is now installed and ready to go.

__Running Image Manager:__

1. Place the Image Manager 2 JAR file in a safe location.  
_Note that it will spawn some files in the same directory, like data storage and logs_.
2. Right-click the JAR file and select `Properties`.
3. In the pop-up window, select the tab `Permissions` and tick the checkbox before `Allow executing file as program`.
4. Close the properties window.
5. Double-click the Image Manager 2 JAR and wait a minute for the program to start.  
_Note that the first start of Image Manager 2 will take a few seconds as it initializes a new environment. Next time it will be faster._

Enjoy Image Manager 2!
