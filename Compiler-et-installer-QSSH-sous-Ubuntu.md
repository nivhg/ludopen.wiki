### Installation des packages pré-requis :

`sudo apt-get install qt5-qmake qt5-default libqt5sql5-mysql libqt5multimedia5 libqt5script5 g++ make`

`sudo apt-get install libbotan-2-dev`

Si ça ne marche pas, faire :

`sudo apt-get install libbotan-2-4`

et

`cd /usr/lib`

`ln -s libbotan-2.so.4.4.0 libbotan-2.so`

### Télécharger et décompresser les sources de QSSH dans le dossier QSsh-master :
https://github.com/lvklabs/QSsh/archive/master.zip

`cd QSsh-master`

`mkdir QSsh-master-build`

`cd QSsh-master-build`

`qmake -qt=5 ../qssh.pro`

`make`

Si vous avez l'erreur "error: ‘Keyed_Filter’ in namespace ‘Botan’ does not name a type", editer le fichier `QSsh-master/src/libs/ssh/sshcryptofacility_p.h` et ajouter la ligne suivante en début de fichier : `#include <botan/filters.h>`

### Installation des bibliothèques sur le système :

`sudo make install`

Créer un nouveau fichier /etc/ld.so.conf.d/qt.conf et ajouter la ligne :
`/lib/qtcreator`

Puis taper :
`sudo ldconfig`