# The GIMP

- [The GIMP](#the-gimp)
  - [Installation de plugins (python-fu)](#installation-de-plugins-python-fu)
  - [Tester un plugin](#tester-un-plugin)

## Installation de plugins (python-fu)

- Copier les scripts dans: `%AppData%\GIMP\2.10\plug-ins`. La version doit probablement être changée.
- Les scripts sont à priori en Python 2.7 (?)
- Plugins:
  - [Toggle Path visiblity](gimp/toggle_path_visiblity.py): permet de cacher/afficher en masse des chemins, surtout après une tentative de vectorisation via [Autotracer](https://www.autotracer.org/fr.html)
  - [Ofnuts' Gimp Tools](http://gimp-tools.sourceforge.net/) et [Ofnuts' Files](https://sourceforge.net/projects/gimp-tools/files/scripts/)

## Tester un plugin

Sous Windows, The GIMP ne fournit pas beaucoup d'indication sur un plugin qui échoue à se lancer.

Il peut être utile de le tester avec Python sous Git for Windows:

```bash
export PATH="/c/Program Files/GIMP 2/bin:$PATH"
export PYTHONPATH="/c/Program Files/GIMP 2/lib/gimp/2.0/python"
$ python gimp/toggle_path_visiblity.py
gimp/toggle_path_visiblity.py is a GIMP plug-in and must be run by GIMP to be used
```

Le message indique que Python a bien pu analyser le code, ce qui devrait éviter quelques soucis.
