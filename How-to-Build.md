To run the source code of DengueME, follow this steps:


**OBS**: It is important to notice that the version of each dependencie **must** be followed. DengueME will not behavior correctly or even build if you use different versions of each of the dependencies.

1. Install all Dependencies:
  + Qt 5.7.x. [Download Link](https://www.qt.io/qt5-7/)  
  + TerraME 1.6 [Download Link](https://github.com/TerraME/terrame/releases)
  + QtCreator. [Download Link](https://www.qt.io/download/) 


2. Now that you have all the dependencies, clone the repository or download the source code.
3. Open QTCreator, import the entire project by importing `Dengueme.pro` file.


4. Qt will ask you to configure a [[QtKit| http://doc.qt.io/qtcreator/creator-targets.html  ]], the QT version should be Qt5.7 and the compiler minGw that comes with QT5.7. 

5. Once you created the QtKit, go to the project tab on QtCreator and see where QtCreator is creating the build folder.

  ![BuildPath](http://i.imgur.com/o5KJHoM.png)
6. Now, move the Models folder to the build folder.
7. The program should work normally.

