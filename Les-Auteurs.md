Définir un auteur permet de générer des pages recensant les épisodes de cette personne. Cela peut être utile si différentes personnes produisent sur le même flux RSS. Pour créer un auteur ajouter simplement un fichier Markdown avec le format suivant dans le dossier `auteur`.

```
name: Richard
image: lien vers l'image
twitter: https://twitter.com/RichardDassaut
instagram: https://instagram.com/michel.dassaut
twitch: https://twitch.tv/RichardDassaut
youtube: https://youtube.com/RichardDassaut
facebook: https://facebook.com/RichardDassaut
website: http://richardthebest.fr
------
C'est qui Richard?

C'est une description au format *Markdown* en bref!
```

Le nom du fichier HTML exporté sera le nom du fichier .md . Pour que le logiciel le reconnaisse, il faut que le nom de votre auteur soit écrit exactement de la même manière dans l'attribut *name* et dans votre champs *author* de votre épisode. Vous pouvez bien sûr spécifier différents auteurs pour un épisode! 