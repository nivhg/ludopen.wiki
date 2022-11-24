
https://github.com/nivhg/ludopen/wiki/Compiler-et-installer-QSSH-sous-Ubuntu

## Ubuntu 18.04
sudo apt-get install qt5-qmake libqt5multimedia5 libqt5script5 g++ make libbotan-2-dev qtbase5-dev qt5-default 

## Ubuntu 22.04 (qt5-default indisponible)
sudo apt-get install qt5-qmake libqt5multimedia5 libqt5script5 g++ make libbotan-2-dev qtbase5-dev

## Installation des bibliothèques sur le système :
sudo make install
echo "/lib/qtcreator" | sudo tee -a /etc/ld.so.conf.d/qtcreator.conf

---

https://github.com/nivhg/ludopen/wiki/Compiler-LudOpen-sous-Ubuntu-18.04

```
sudo apt install qtcreator cmake libqt5sql5-mysql qtscript5-dev qttools5-dev qtmultimedia5-dev qtbase5-private-dev libssh-dev git
```

### Si erreur ‘X509’:

```
../../../../src/libs/ssh/sshkeygenerator.cpp:114:20: error: ‘X509’ has not been declared
  114 |         pipe.write(X509::PEM_encode(*key));
```

Ajouter cette ligne au fichier src/libs/ssh/sshkeygenerator.cpp:
```
#include <botan/x509_key.h>
```

### Si erreur de conflit sur les paquets "qtbase5-private-dev" / "udev"

Installer dans l'ordre:

```
sudo apt install udev
sudo apt install qtbase5-private-dev
```
