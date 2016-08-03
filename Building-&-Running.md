# Building & Running
## Dependencies
+ Qt 4.8.x. [Download Link](https://download.qt.io/archive/qt/4.8/4.8.4/)
+ MinGW 4.2 - Gcc 4.8. [Download Link](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win64/Personal%20Builds/rubenvb/gcc-4.8-release/)
+ TerraME 1.6 [TerraMe]()
+ If you are using windows, it will be easier if you download the following folder, it contains the right MinGW, QtCreator and Qt4.8. [Download Link](http://www.mediafire.com/download/vcw4bbn2eaamq3i/qtenv.7z)

Download link 
+ [[MediaFire (QT + QTCreator + MinGW )|http://www.mediafire.com/download/vcw4bbn2eaamq3i/qtenv.7z]]
+ [[TerraME 1.6|https://github.com/TerraME/terrame/releases]]

## Building the environment  
### Windows
First of all, install TerraME 1.6. Make sure that the path variable is configured and that it works fine. For more information on TerraMe please refer to [[TerraME Wiki| https://github.com/TerraME/terrame/wiki]]

To use QT and MinGW unzip all the files in any folder.  
Open your terminal or cmd sheel. Go to the folder 4.8.6 (Qt folder), and run the command "configure".   
You should see a screen asking if you want to use the Open Source or Enterprise version of Qt, choose Open Source.  
If instead of this screen you see a screen containing options for the command configure, it means that QT could not figure out which operational system you are using. To solve it, just run :   

configure -platform <Your platform>  
 
win32-g++   
win32-msv(Year)  

This will create all necessary files to make Qt4 work.
Qt is now ready to be used.

Open QtCreator and configure a QtKit, refer to QT documentation to configure the [[QtKit| http://doc.qt.io/qtcreator/creator-targets.html  ]]

Remember to configure the gcc compiler and the qt version using the ones inside the folder that you downloaded. 

To compile your project, we advise you to set the release path pointing to the Debug folder(QtCreator project configurations). Inside of the Debug folder you can find a folder called Models, this folder is necessary, so you can have access to all models that already work.

If you desire to point another release path, please transfer the models folder to this folder.
###Linux
Install qt4 and you are good to go

+  Debian Based


`sudo apt-get install libqt4-dev`


+ Arch Based


`pacman -Sy qt4`

## Running

## Standalone
### Windows


+ In the releases tab you may find a standalone version
+ Download and open the exe file (Windows)


### Linux
+ Download the source code from master branch. 
+ Move the zip folder to Documents and unzip all its contents `unzip DengueME-master.zip`
+ Go to code src folder and type `qmake -qt4`
+ Now, `sudo make install`
+ You should be able to find DengueME in your programs.

## Via Source Code
### Windows
+ Download the source code from master branch.  
+ Open Qt Creator and import the code.
+ Use the QtKit that you configured to run the code.



