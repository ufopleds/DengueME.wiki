## Requirements 
* **TerraME 1.6**: DengueME requires the installation of TerraME platform to run models. Please visit <http://www.terrame.org> for further information about TerraME, and for install instructions see <https://github.com/TerraME/terrame/wiki>.

## Windows

1. Download the ZIP file corresponding to the last version available at the release page (https://github.com/ufopleds/DengueME/releases).
2. Extract (unzip) the file into a directory in your disk (e.g. C:\ or D:\).
3. Open the `dengueme.exe` file.

## Linux

If you want DengueME installed on your Linux, you must follow some steps:

1. Install qt5. 
   + To install qt5, open your terminal and type one of the following commands (Or you may go to qt website and see their tutorial, http://doc.qt.io/qt-5/linux.html):
      +  Debian Based:

      `sudo apt-get install build-essential libgl1-mesa-dev`

       `sudo apt-get install qt5-dev`

      + Arch Based:

       ``pacman -Sy qt5``


2. Download the DengueME source code (zip/tar.gz) corresponding to the last version available at the release page (https://github.com/ufopleds/DengueME/releases).
3. Move DengueME zip/tar.gz to your Documents.
4. Unzip the folder using your terminal. `unzip DengueME-master.zip`
5. Move to the src folder `cd ~/DengueME-master/source/src`
6. Run `sudo qmake -qt5`
7. Run `sudo make install`
8. DengueME will be in your programs.
