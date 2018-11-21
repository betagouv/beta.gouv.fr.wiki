Les mailing-lists suivantes sont disponibles. Toutes les adresses sont à postfixer de `@beta.gouv.fr`.

| Adresse       | Objet                                                                                                           | Destinataires                                           | Expéditeurs attendus                   |
|---------------|-----------------------------------------------------------------------------------------------------------------|---------------------------------------------------------|----------------------------------------|
| `contact`     | Toutes demandes entrantes. Stratégie.                                                                           | Membres volontaires.                                    | Prospects. Membres. Hiérarchie DINSIC. |
| `compta`      | Achats, facturation, refacturation…   | Membres volontaires.                                    | Prestataires. Interlocuteurs DINSIC. Administrations partenaires. |
| `incubateur`  |                                                                                                                 | Tous les [membres actifs](https://beta.gouv.fr/communaute). | Membres. Secrétariat.                  |
| `recrutement` | Candidatures.                                                                                                   | Membres volontaires.                                    | Candidats. Secrétariat.                |
| `dinsic`       | Rares éléments administratifs nécessitant un lien contractuel (fiches de paie, gestion des ordres de mission…). | Membres agents de la DINSIC.                                | Secrétariat. Hiérarchie DINSIC.        |
| `alumni`      | Nouvelles de l'incubateur, possibilités de retrouvailles.                                                       | Ancien·ne·s membres n'ayant plus de relation contractuelle. | Membres.                               |
| `coachs`     | Discussions, tips, infos sur le coaching de Startups d'Etat                                                                           | Membres volontaires.                                    | Les membres de la NL. |



## Listes spécifiques aux produits

Chaque Startup dispose de sa propre adresse de contact, généralement sous la forme `contact@<identifiant_startup>.beta.gouv.fr`. Chaque adresse peut être trouvée sur la [fiche de la Startup](https://beta.gouv.fr/startups).

Vous pouvez gérer les destinataires des listes via les commandes Slack `/emails list` et `/emails join` depuis le salon `#incubateur-secretaria`. Par exemple `/emails list contact@<identifiant_startup>.beta.gouv.fr` et `/emails join contact@<identifiant_startup>.beta.gouv.fr <membre>@beta.gouv.fr`.

Pour créer une nouvelle adresse de contact, il faut le rajouter dans la configuration de la commande `/emails` en faisant une pull request sur le repo github `betagouv/slack-ovh` : https://github.com/betagouv/slack-ovh/blob/master/config.js (Il faut respecter l'ordre alphabétique de la liste).

```
{
      id: "handle_de_la_mailing_list",
      description: "Déscription de l'usage fait de la mailing list",
},
```