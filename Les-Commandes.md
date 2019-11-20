Pour le moment, Castbuilder contient 3 commandes. Vous trouverez toutes les informations nécessaires pour les utiliser.

Chaque commande à un paramètre `path` optionnel qui spécifie le chemin d'accès de votre dossier contenant votre podcast.

## castbuilder
Commande de base de castbuilder. Elle vous affiche tout simplement l'aide!

```
Usage: castbuilder [options] [command]

Options:
  -V, --version            Afficher la version du programme
  -h, --help               Afficher cette aide

Commands:
  init [path]              Crée l'arborescence basique des fichiers
  render [options] [path]  Crée le site web et le flux RSS à partir des fichiers présents
  new [options] [path]     Crée un nouvel épisode

  > Utilisez castbuilder [nom d'une commande] --help pour avoir plus d'informations sur les options d'une commande
```

## castbuilder init
Cette commande permet d'initialiser l'arborescence de votre podcast.

```
Usage: castbuilder init [options] [path]

Crée l'arborescence basique des fichiers

Options:
  -h, --help  Afficher cette aide
```

## castbuilder new
Cette commande permet de générer un nouvel épisode de podcast, avec ou sans aide. L'argument `-e` permet d'activer un mode itératif qui vous posera les questions à propos de votre épisode les une après les autres.

```
Usage: castbuilder new [options] [path]

Crée un nouvel épisode

Options:
  -e, --easy  Active le mode facile
  -t, --template <File path> Permet de spécifier le chemin vers un fichier .md servant de description par défaut.
  -h, --help  Afficher cette aide
```

## castbuilder render
Cette commande permet tout simplement de créer votre site web à partir des fichiers présents dans votre arborescence. Vous pouvez utiliser les options `-p`, `-e` ou `-f` pour spécifier les fichiers .mustache ou .xsl qui devront être utilisés pour rendre votre site web.

```
Usage: castbuilder render [options] [path]

Crée le site web et le flux RSS à partir des fichiers présents

Options:
  -o, --override                      Supprime le fichier output/ avant de créer l'arborescence
  -p, --template-podcast <file path>  Spécifie le fichier .mustache qui servira de template pour le rendu de l'index
  -e, --template-episode <file path>  Spécifie le fichier .mustache qui servira de template pour le rendu des épisodes
  -f, --template-feed <file path>     Spécifie le fichier .xsl qui servira de template pour l'affichage du flux RSS
  -a, --template-author <file path>        Spécifie le fichier .mustache qui servira de template pour le rendu des auteurs
  -i, --template-author-index <file path>  Spécifie le fichier .mustache qui servira de template pour le rendu de l'index des auteurs
  -h, --help                          Afficher cette aide
```