Pour créer une adresse mail :
- aller sur slack dans le canal `#incubateur-secretaria`
- taper la commande `/compte`
- la syntaxe s'affiche pendant qu'on saisis `/compte`, en auto-complétion (attendre un peu, ne pas taper trop vite)

Attention : avec ou sans redirection, une adresse existante est demandée.

# Comment fonctionnent les adresses mail @beta.gouv.fr ?

> Nous utilisons OVH pour le service de courrier électronique.

Ton adresse peut être une redirection ou un compte à part entière. La différence tient à la façon de _recevoir_ des mails à cette adresse. De plus, dans le deuxième cas, tu pourras _envoyer_ des mails à partir de cette adresse.

(Plus précisément - dans les deux cas tu _devrais pouvoir_ envoyer des mails à partir de l'adresse `beta.gouv`, mais si tu optes pour une redirection simple, tu ne recevras pas les informations qui te permettraient de configurer ton accès au serveur d'expédition beta.gouv.)


## Comment recevoir des mails ?

Si tu as opté pour une redirection, tes mails sont retransmis à ton adresse principale.

Si tu as un compte à part entière, tu peux consulter tes mails sur [RoundCube](https://mail.ovh.net/roundcube/). Des informations complémentaires pour la [Configuration IMAP](https://docs.ovh.com/fr/fr/web/emails/mail-mutualise-guide-configuration-outlook-2013/#configuration-imap) sont disponibles sur le site d'OVH.


## Comment envoyer des mails ?

Configure un compte d'envoi sur ton client mail, en le reliant au serveur `ssl0.ovh.net` avec ton adresse mail comme identifiant et le mot de passe que tu as choisi à la création. Tu peux aussi utiliser RoundCube comme ci-dessus.

Voir [le guide](https://docs.ovh.com/fr/fr/web/emails/) de configuration.

**Evite d'utiliser ta boîte mail pour des envois en masse**, utilise plutôt un service dédié. L'envoi en masse depuis un compte individuel est susceptible de lever des alertes chez nos fournisseurs d'infrastructure : en gros si tu abuses, tu risques de bloquer l'envoi de mails pour tous les copains ! Plusieurs services sont utilisés (SendInBlue, Mailjet, etc.) - demande sur #incubateur-ops par exemple si tu ne sais pas par où commencer.

## Comment configurer la signature de ton mail @beta.gouv.fr ?

Comme ci-dessous ! (Suggestion de présentation; photo non contractuelle.)

> _Prénom Nom_ <br/>
> Équipe _Nom de ta Startup_ <br/>
> Incubateur de Services Numériques / beta.gouv.fr <br/>
> Service du Premier Ministre <br/>
> 20 avenue de Ségur, 75007 Paris

## Que faire si t'as perdu ton mot de passe ?

Il faut passer par OVH. Demandes à quelqu'un qui y a accès de t'aider.

# Voir aussi

[[Comment gérer ses listes de diffusion | listes-de-diffusion ]]

