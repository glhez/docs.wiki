# Windows

- [Windows](#windows)
  - [Restaurer les permissions par défaut sous Windows](#restaurer-les-permissions-par-défaut-sous-windows)
  - [Activer le compte administrateur local (et redevenir simple utilisateur par la même occasion)](#activer-le-compte-administrateur-local-et-redevenir-simple-utilisateur-par-la-même-occasion)
  - [Désactiver l'estompage de l'UAC](#désactiver-lestompage-de-luac)
  - [Extraire le menu Démarrer de Windows 10](#extraire-le-menu-démarrer-de-windows-10)
  - [Réparer (?) les Jump List sous Windows 10](#réparer--les-jump-list-sous-windows-10)

## Restaurer les permissions par défaut sous Windows

Avec une console admin, faire un `icacls <dossier> /reset /C /T`

Où `<dossier>` correspond au dossier ayant des mauvaises permissions.

Description des options (copiée depuis `icacls /?`)

- `/reset` : remplace les listes de contrôle d’accès par les listes héritées par défaut pour tous les fichiers correspondants. **Doit être la première option après le fichier/dossier**.
- `/T` indique que cette opération est effectuée sur tous les fichiers/répertoires correspondants qui se trouvent sous les répertoires spécifiés dans le nom.
- `/C` indique que cette opération se poursuivra sur toutes les erreurs de fichiers. Les messages d’erreurs continueront à s’afficher.

## Activer le compte administrateur local (et redevenir simple utilisateur par la même occasion)

Sous Windows 10:

- Ouvrir une invite de commande en mode administrateur
- Taper `net user Administrateur` : le compte doit être inactif par défaut.
- Pour activer le compte, il faut taper `net user Administrateur /active:yes` pour activer le compte administrateur (ou à l'inverse, `/active:no` pour désactiver).
- Il faut ensuite lui définir un mot de passe (il n'y en a pas par défaut): `net user Administrateur *`
- Une fois ce compte autorisé, vous pouvez vous connecter avec et passer votre utilisateur classique comme simple utilisateur (un peu comme sous Linux).

## Désactiver l'estompage de l'UAC

Il faut rechercher les paramètres de contrôle de compte d'utilisateur (UAC) : la valeur par défaut est _M'avertir uniquement quand des applications tentent d'apporter des modifications à mon ordinateur_ (sur l'échelle, c'est le niveau juste avant le plus haut).

Il faut passer l'option au niveau inférieur (niveau juste après le plus bas).

**Note :** si ce n'est pas recommandé par Microsoft, cela permet toutefois de continuer de faire autre chose, certains programmes étant parfois pernicieux à demander des permissions au moment où ils ne devraient pas.

## Extraire le menu Démarrer de Windows 10

- [Export-StartLayout](https://docs.microsoft.com/en-us/powershell/module/startlayout/export-startlayout?view=win10-ps)
- [Import-StartLayout](https://docs.microsoft.com/en-us/powershell/module/startlayout/import-startlayout?view=win10-ps)

Si le fichier XML est facile à éditer, l'import ne fonctionne que par profil par défaut et n'est donc pas utilisable pour corriger les déficiences de l'outil telle que l'impossibilité d'épingler deux fois la même application mais avec des paramètres différents (version à la date d'écriture : 10.0.17763.379)

## Réparer (?) les Jump List sous Windows 10

Les _Jump List_ ([voir ici][1] pour une lecture technique) permettent d'accéder aux fichiers récemment ouvert dans/épinglés pour une application.

Ils sont stockés sous forme de fichiers dans les dossiers suivants:

- Fichiers récents: `%APPDATA%\Microsoft\Windows\Recent\AutomaticDestinations`
- Fichiers épinglés: `%APPDATA%\Microsoft\Windows\Recent\CustomDestinations`

Si la _Jump List_ échoue, on peut aussi purger la liste des fichiers récents (ça peut aider).

On peut trouver ça comme erreur dans l'observateur d'événements:

```text
Impossible de démarrer un serveur DCOM : {C82192EE-6CB5-4BC0-9EF0-FB818773790A}. L’erreur
« 2147943140 »
s’est produite lors du démarrage de la commande :
C:\WINDOWS\System32\rundll32.exe shell32.dll,SHCreateLocalServerRunDll {c82192ee-6cb5-4bc0-9ef0-fb818773790a} -Embedding
```

On peut trouver la CLSID via la base de registre : `Ordinateur\HKEY_CLASSES_ROOT\CLSID\{c82192ee-6cb5-4bc0-9ef0-fb818773790a}` qui donne `JumpViewExecuteHelper`.

[1]: https://www.blackbagtech.com/blog/windows-10-jump-list-forensics/
