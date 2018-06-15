### Installation des packages pré-requis :

`sudo apt-get install qt5-qmake qt5-default libqt5sql5-mysql g++ make libbotan-2-dev`

### Télécharger et décompresser les sources de QSSH dans le dossier QSsh-master :
https://github.com/lvklabs/QSsh/archive/master.zip

`cd QSsh-master`

`mkdir QSsh-master-build`

`cd QSsh-master-build`

`qmake -qt=5 ../qssh.pro`

`make`

### Installation des bibliothèques sur le système :

`sudo cp -av lib/* /usr/lib`