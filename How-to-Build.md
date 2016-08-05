To run the source code of DengueME, follow this steps:


**OBS**: It is important to notice that the version of each dependencie **must** be followed. DengueME will not behavior correctly or even build if you use different versions of each of the dependencies.

1. Install all Dependencies:
  + Qt 4.8.x. [Download Link](https://download.qt.io/archive/qt/4.8/4.8.4/)
  + MinGW 4.2 - Gcc 4.8. [Download Link](https://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win64/Personal%20Builds/rubenvb/gcc-4.8-release/)
  + TerraME 1.6 [Download Link](https://github.com/TerraME/terrame/releases)
  + QtCreator. [Download Link](https://www.qt.io/download/)

  

  If you are using windows, it will be easier if you download the following folder, it contains the right MinGW, QtCreator and Qt4.8. [Download Link](http://www.mediafire.com/download/vcw4bbn2eaamq3i/qtenv.7z). 

   If you choose to do so, once you downloaded it, unzip the folder and using your cmd or terminal, run `configure -plataform win32-g++` inside of Qt4.8 folder. This should install Qt4.8 in your computer.

2. Now that you have all the dependencies, clone the repository or download the source code.
3. Open QTCreator, import the entire project by importing `Dengueme.pro` file.


4. Qt will ask you to configure a [[QtKit| http://doc.qt.io/qtcreator/creator-targets.html  ]], the QT version should be Qt4.8 and the compiler GCC 4. If you downloaded the folder containing them, just configure the paths to their folder. If you download it separated, find it on your system and point the path to them.

  ![QtKit](http://i.imgur.com/fClFpKN.png)
  ![QtKit 2](http://i.imgur.com/UE97Ozi.png)
5. Once you created the QtKit, go to the project tab on QtCreator and see where QtCreator is creating the build folder.

  ![BuildPath](http://i.imgur.com/o5KJHoM.png)
6. Now, move the Models folder to the build folder.
7. The program should work normally.

