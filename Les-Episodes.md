Castbuilder permet de générer vos épisodes directement via la commande `castbuilder new -e`, mais il se peut que vous ayez envie d'avoir plus de prise de main sur votre fichier, et de compléter des champs à la main. Ou tout simplement de modifier des informations une fois l'épisode généré. Alors voici tous les champs disponible pour les épisodes.

```Markdown
---
title: Titre de votre épisode
author: Auteur de l'épisode
audio: Lien vers le fichier MP3
pubDate: Date de publication (Timestamp Javascript!)
duration: La durée de votre épisode (au format hh:mm:ss ou mm:ss)
image: lien vers l'image, encore une fois présente dans le dossier img/
keyword: les tags de votre épisode sur iTunes
url: L'URL de l'article associé à votre épisode (Si vide, il est comblé automatiquement lors du rendu)
episode: Numéro de l'épisode (0 si il n'y en a pas) [OPTIONNEL]
season: Numéro de la saison (0 si il n'y en a pas) [OPTIONNEL]
episodeType: Type de l'épisode (full, trailer, bonus) [OPTIONNEL]
---
Encore une fois une description *en Markdown*

%website%
Tout texte entre ces éléments ne sera affiché uniquement sur le site web!
%/website%

%feed%
Et celui ci uniquement dans le flux RSS
%/feed%
```

Il faut savoir que le GUID de l'épisode (et son nom de page sur le site généré), sera le nom du fichier de votre épisode.