Pour créer une adresse mail :
- aller sur slack dans le canal `#incubateur-secretaria`
- taper la commande `/compte`
- la syntaxe s'affiche pendant qu'on saisis `/compte`, en auto-complétion (attendre un peu, ne pas taper trop vite)

Attention : avec ou sans redirection, une adresse existante est demandée.

# Comment fonctionnent les adresses mail @beta.gouv.fr ?

> Nous utilisons OVH pour le service de courrier électronique.

Ton adresse peut être une redirection ou un compte à part entière. La différence tient à la façon de _recevoir_ des mails à cette adresse; dans les deux cas tu pourras _envoyer_ des mails à partir de cette adresse et la façon de le faire sera la même.


## Comment recevoir des mails ?

Si tu as opté pour une redirection, tes mails sont retransmis à ton adresse principale.

Si tu as un compte à part entière, tu peux consulter tes mails sur [RoundCube](https://mail.ovh.net/roundcube/). Des informations complémentaires pour la [Configuration IMAP](https://docs.ovh.com/fr/fr/web/emails/mail-mutualise-guide-configuration-outlook-2013/#configuration-imap) sont disponibles sur le site d'OVH.


## Comment envoyer des mails ?

Configure un compte d'envoi sur ton client mail, en le reliant au serveur `ssl0.ovh.net` avec ton adresse mail comme identifiant et le mot de passe que tu as choisi à la création. Tu peux aussi utiliser RoundCube comme ci-dessus.

Voir [le guide](https://docs.ovh.com/fr/fr/web/emails/) de configuration.

## Comment configurer la signature de ton mail @beta.gouv.fr ?

Comme ci-dessous ! (Suggestion de présentation; photo non contractuelle.)

> _Prénom Nom_ <br/>
> Équipe _Nom de ta Startup_ <br/>
> Incubateur de Services Numériques / beta.gouv.fr <br/>
> Service du Premier Ministre <br/>
> 20 avenue de Ségur, 75007 Paris

# Comment être ajouté à une [[liste de diffusion | listes-de-diffusion ]]

À l'heure actuelle, il faut demander sur [🔒`#incubateur-secretaria`](https://startups-detat.slack.com/messages/incubateur-secretaria/).

La plupart des listes de diffusion est gérée via l'interface OVH :
- Rubrique : _Emails_
    - Section : _beta.gouv.fr_
        - Bouton à droite : _Gestion des redirections_
            - Bouton à droite : _Ajouter une redirection_

À la création de la redirection, il est important de **ne pas conserver une copie du mail** pour ne pas encombrer le serveur mail de courriers électroniques _inutiles_.
