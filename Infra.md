Cette page regroupe toutes les ressources techniques/infra partagées. Tu peux demander de l'aide sur ces sujets sur Slack dans [🔒`#incubateur-ops`](https://startups-detat.slack.com/messages/incubateur-ops/) et, s'il y a un délai important, ouvrir également un ticket dans [Trello](https://trello.com/invite/b/LQONIILQ/44ad5ab3073e83030067cc1b1c8ce968/infra) pour le suivi dans la durée.

# Gitlab

Aller [Gitlab](https://gitlab.incubateur.net)

Demander le mot de passe _Basic Auth_ dans [🔒`#incubateur-ops`](https://startups-detat.slack.com/messages/incubateur-ops/).

Se créer un compte sur le gitlab puis créer ou rejoindre les projets.

# Mailjet

Un compte Mailjet partagé est ouvert à ton équipe si elle souhaite en profiter. Le niveau actuel est "Crystal Premium" qui permet d'envoyer 60,000 mails par mois (on en est encore loin).

Mailjet est une solution d'e-mailing hébergée en France et adaptée aux usages transactionnels (une API permet à ton appli d'envoyer des mails avec une adresse d'expéditeur en `@beta.gouv.fr` ou `@tastartup.beta.gouv.fr`) ou "marketing" (envoi d'une newsletter régulière ou de campagnes ponctuelles). Mailjet *n'est pas* la bonne solution si tu souhaites seulement envoyer des mails manuellement au nom de ton équipe, pour cela utilise ton compte mail personnel `nom.prenom@beta.gouv.fr`.

Pour accéder au compte Mailjet le modèle est celui de la délégation, on va t'inviter (typiquement avec les droits admin et typiquement avec ton adresse @beta.gouv.fr). Demande sur le canal `#incubateur-secretaria`.

## Validation de l’expéditeur

L’expéditeur doit être validé. Toutes les adresses `@beta.gouv.fr` sont validées. Si vous utilisez votre propre sous-domaine `startup.beta.gouv.fr`, vous pouvez valider une adresse individuellement sur https://app.mailjet.com/account/sender. L’ajout de tout le sous-domaine nécessitera l’ajout d’un champs dans la configuration DNS.

## DKIM et SPF

Si vous voulez utiliser votre propre sous-domaine, suivez les instruction de Mailjet afin de demander l’ajout des bonnes information dans la configuration DNS.

Cela permet de s’assurer que le mail arrive à destination et ne soit pas considéré comme du SPAM.

# Piwik

Une instance Piwik est disponible [ici](http://stats.data.gouv.fr/). Vous pouvez demander sur [🔒`#incubateur-ops`](https://startups-detat.slack.com/messages/incubateur-ops/) un compte pour votre Startup.

# Sendgrid

# Heroku

Certains produits sont hébergés sur Heroku, d'autres l'utilisent uniquement comme hébergement secondaire pour des review apps.

# Docker Hub

On a [un compte](https://hub.docker.com/u/betagouv) pour stocker des images.