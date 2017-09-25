_Le contenu ci-dessous a originalement été consolidé par [Étalab](https://semestriel.framapad.org/p/Retours_XP_Hackathons)_

Préparation
-----------

### Équipe

- Constituer une vraie équipe-projet dès le debut : un·e responsable salle et matériel, un·e responsable data, un·e responsable accès aux données, un·e responsable com'/participants, un·e responsable déroulé de l'évenement.
- Exemple de [note de cadrage](https://drive.google.com/open?id=0B4-Ku7NUunvXYXF6VjlvOFJzRzA) pour l'organisation d'un hackathon.

### Logistique / matériel

#### Constitution d'un kit Hackathon/Barcamp

- Points d'accès WiFi + routeur/switches
- Des câbles RJ45 (dont quelques longs et/ou prises CPL)
- Une clé USB pour 4 participants (pour qu'ils puissent se les passer rapidement)
- Un ou deux disques durs externes pour les données volumineuses
- Tous les adaptateurs pour vidéoprojecteur
  - USB → HDMI
  - VGA → DVI
  - Mini DisplayPort → VGA
  - Mini DisplayPort → HDMI
- Un poste minimaliste dédié au vidéoprojecteur (type netbook premier prix avec les connectiques qu'il faut).
- Télécommande / pointeur.

###Préparation salle
- rangées de chaises face à l’écran
-  videoprojecteur avec logo beta.gouv.fr en plein écran
- drapeaux devant si dispo (solennel !)
- table pour jury face à l’écran
- de l’espace suffisant pour les présentateurs
- différentes tables dans les coins de la salle pour préparer les pitchs
- commander café, jus, gâteaux


### Données

- Obtenir les données ouvertes pour l'occasion au moins 2 semaines avant l’événement.
- Vérifier leur état d'anonymisation si besoin.
- Documenter les principaux jeux de données avant l’événement.

### Communauté

- Communiquer sur l'événement (blog d'Étalab, Twitter…).
- Ouvrir systématiquement un pad pour que les gens puissent se préparer avant sur certains sujets.
- Vérifier qu'il n'y a pas de collision avec un autre événement sur le même créneau pour la même communauté.

Déroulement
-----------
### Introduction
- intro par le Maître de Cérémonie Dila : intention et agenda de la journée
- présentation de l’incubateur et du process
- présentation des coachs et du jury

### Phase de coaching des candidats
* les coachs s’installent sur chaque table de préparation (dans des coins de la salle pour ne pas se déranger)
* les candidats tournent d’une table de coach à l’autre (optionnellement prévoir des cadences de 20’, mais l’auto-discipline a bien fonctionné)
* le coach invite le candidat à pitcher immédiatement son idée en moins de 3 min
* le coach simule le jury en challengeant le candidat
* le coach debriefe le candidat. Commencer par les qualités du pitch puis les axes d’amélioration (voir chapitre “comment coacher les candidats?”)

### Pitch
* tirage au sort d’ordre de passage
* chaque candidat pitche le jury en moins de 3’
* questions du jury en 7’
* délibération du jury (env 30’)
* annonce des résultats

### Général
- Inviter les participants à publier leurs réutilisations sur data.gouv.fr dès le début de l'événement et leur rappeler à la fin.
- Inviter les participants à publier leur slides dès le début de l’événement et leur rappeler à la fin.
- prendre des photos de chaque candidat : pendant la préparation, et pendant son pitch final
- (Re)tweeter les moments forts de l'événement.
- Limiter la durée des interventions/pitchs pour un démarrage rapide.

### Conseils de coaching :
sur le fond :
* intensité : le problème est-il suffisamment intense pour accrocher la cible ? conseil  : chercher des indices  de preuve (plaintes par mail, tel, réseaux sociaux, forums, …)
* taille : la cible concernée est-elle suffisamment large pour mériter l’investissement ? conseil : chercher des stats disponibles ? prévoir une perspective de dizaines de milliers de personnes à terme
* solutions actuelles : comment font les gens actuellement ? et pourquoi cela ne les satisfait pas ? Conseil : penser aux solutions non informatiques, contournements, recours par mail, téléphone, …
* partenaires : qui sont les partenaires de l’administration ou autres nécessaires au service ? Quel est l'intérêt pour le partenaire ?
* proposition de valeur unique : quelle est la promesse de valeur ajoutée que propose le service par rapport aux solutions actuelles. Conseil : penser promesse de bénéfice, pas encore la solution
* solution : idée de solution pour résoudre drastiquement le problème. Conseil : montrer une piste de solution, sans détail et sans s’y attacher. Montrer plutôt sa capacité à exploiter les nouveaux leviers du numériques pour résoudre les problèmes
* mise sur le marché : avec qui commencer rapidement ? quel sous-segment d’usagers, sur quel sous problème, avec quel partenaire ? Conseil : affiner le premier sous-marché  : des premiers utilisateurs les plus concernés. Des premiers partenaires/ administrations les plus motivées et avec le moins de travail à faire. Des premières fonctionnalités ou expérimentations à tester très rapidement
* mission organisation : quel est le rapport entre le problème à résoudre et la mission sociale de l'organisme sponsor ? 


Sur la forme :
*clarté: un usager lambda comprendrait le pitch. Conseil : pas de jargon. expliquer comme à sa mère.
*concision : pitch en moins de 3’, réponse aux questions en - d’une minute. Conseil : regarder sa montre, faire des pauses pour préparer le prochain message
*passion : le candidat transmet son envie de traiter le problème. Conseil : moduler la voix, faire des pauses
* émotion : accrocher le jury par le partage d'une émotion. Ne pas rester sur l'administratif et technique. Par ex. en racontant une expérience individuelle(réelle si possible). Elargir en montrant l'ampleur du problème 


### Lieu

- Facilement accessible.
- Donner le maximum d'informations pratiques pour s'y rendre.

### Format et distribution des données

- Base relationnelle : ce choix s'était révélé concluant lors de l'ouverture du DAMIR, il devient plus difficile de ne retenir que cette solution lorsque les données proposées sont volumineuses et hétérogènes.
- Un serveur distant est un moyen simple de travailler sur les données sans récupérer trop de choses. Bien tester les performances en amont pour déterminer si cette solution est viable avec tous les participants.
- Fournir égalemetn des dumps dans un format exploitable (CSV/JSON) en deux versions : complets et échantillons sous la forme de fichiers plats type `.csv.tgz` (`csv.tar.xz` a un excellent taux de compression, dans le cas des grosses bases la différence est notable).
- Si possible, exposer les datasets sur `data.gouv.fr`.
- Clés USB.
- Torrent, à privilégier pour la distribution en local.

Suivi
-----

- Publier un article de récap' sur le blog avec des liens vers les réutilisations et vers les présentations.
- Faire un débrief sur les retours des participants sur les données, les outils, l'événement, le lieu…
