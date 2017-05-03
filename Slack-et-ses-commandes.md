Nous avons doté notre Slack d'un certain nombre de commandes "slash" pour nous faciliter la vie:

## `/trad`

Pour documenter les acronymes administratifs étranges, la commande /trad est disponible sur Slack ! N'hésite pas à enrichir ce glossaire partagé au fur et à mesure de tes découvertes :wink:

_Le bot glossaire de Slack est une instance de [`glossary-bot`](https://github.com/codeforamerica/glossary-bot) hébergée sur Heroku (id : glossaire-betagouvfr) sur le compte de @MattiSG._

## `/compte`

Cette commande est disponible pour faciliter l'accueil des nouveaux et nouvelles en leur créant un compte mail. Utilisez-la dans le canal `#incubateur-secretaria` exclusivement ! Sa syntaxe est :

```
/compte prenom.nom [*]adresse@mail.com password
```

où `prenom.nom` est l'identifiant correspondant à une fiche personnelle *déjà publiée sur beta.gouv.fr*, `adresse@mail.com` est l'adresse à laquelle on notifiera la création du compte, et vers laquelle les mails seront redirigés (cette redirection est optionnelle et peut être inhibée en ajoutant une étoile devant l'adresse), et enfin le mot de passe que la personne concernée vous aura soufflé à l'oreille. (Ne vous inquiétez pas, le mot de passe ne sera pas affiché sur le canal Slack.)

_Commande implémentée par [`betaGouvBot`](https://github.com/sgmap/betaGouvBot) hébergée sur le Heroku de l'Incubateur._

## `/badge`

Utilisez cette commande dans le canal `#incubateur-secretaria` exclusivement ! Pour transmettre une demande de badge au secrétariat, tout simplement :

```
/badge prenom.nom
```

où `prenom.nom` est l'identifiant correspondant à une fiche personnelle *déjà publiée sur beta.gouv.fr*.

_Commande implémentée par [`betaGouvBot`](https://github.com/sgmap/betaGouvBot) hébergée sur le Heroku de l'Incubateur._
