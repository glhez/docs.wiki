# Liens

- [Liens](#liens)
  - [Récupérer des commits "unreachable"](#récupérer-des-commits-unreachable)
  - [Faire des diff sans wrapper](#faire-des-diff-sans-wrapper)
  - [Nettoyage](#nettoyage)
  - [Configuration de git](#configuration-de-git)
  - [Changer le nom de l'utilisateur et son email en local (au niveau du repo seulement)](#changer-le-nom-de-lutilisateur-et-son-email-en-local-au-niveau-du-repo-seulement)
  - [Positionner l'indicateur _executable_ sur un fichier Bash/etc](#positionner-lindicateur-executable-sur-un-fichier-bashetc)

## Récupérer des commits "unreachable"

```bash
git fsck --unreachable --lost-found | \
  grep commit | \
  sed -r -e 's/unreachable commit //g' | \
  while read s; do git branch "dangling/${s}" "$s" ; done
```

- Crée autant de branche qu'il y a de commits "unreachable".
- Les commits peuvent être invalides si les objets associés ont été supprimés.

Voir [Stackoverflow](https://stackoverflow.com/questions/8498471/find-all-dangling-commits-with-a-given-ancestor-git).

## Faire des diff sans wrapper

```bash
GIT_PAGER='less -FRSX' git diff ...
```

## Nettoyage

Faire partir les reflogs inutilisés :

```bash
git reflog expire -n --verbose --all
git reflog expire -n --expire=0days --rewrite --updateref --verbose --all
```

Et supprimer les objets inutilisés :

```bash
git gc --aggressive --prune='0 days'
```

## Configuration de git

Pour le proxy :

```bash
git config --global http.proxy x.y.z.a:P
```

Pour les mots de passe : si on passe par du https, git va demander un mot de passe. Cela peut être évité en jouant avec
la configuration `credential.helper` (qui peut être locale ou globale).

- Cache temporaire : ne demande le mot de passe qu'une fois un certain temps écoulé, ce temps pouvant être configuré.

  ```bash
    git config --global credential.helper cache
  ```

- Stockage en clair : stocke que dans `~/.git-credentials` l'url `https://user:password@host`.

  ```bash
        git config --global credential.helper store
  ```

## Changer le nom de l'utilisateur et son email en local (au niveau du repo seulement)

```bash
git config --local user.name 'Foo Bar'
git config --local user.email 'foo.bar@example.com'
```

## Positionner l'indicateur _executable_ sur un fichier Bash/etc

```bash
git add --chmod=+x file
```

Voir cette réponse : [How to create file execute mode permissions in Git on Windows?](https://stackoverflow.com/questions/21691202/how-to-create-file-execute-mode-permissions-in-git-on-windows)
