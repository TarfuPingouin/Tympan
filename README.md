# Tympan 2.20.2

Tympan est une application d’entraînement à la lecture au son du Morse (méthode Koch), en un seul fichier : `index.html`.
Conformément à la méthode, le code n’est jamais représenté par écrit : on apprend chaque caractère par son son uniquement.

## Utilisation en local

Ouvrez `index.html` dans votre navigateur (double-clic). Rien à installer.

Les données (réglages, indicatif, historique) sont stockées dans le navigateur, séparément pour chaque adresse : la version ouverte en local et celle d’un serveur ne partagent pas leurs données. Pour passer de l’une à l’autre, ou d’un appareil à un autre, utilisez Paramètres > Exporter toutes les données, puis Fusionner une sauvegarde (ajoute les séances sans doublon et garde la leçon la plus avancée) ou Restaurer une sauvegarde (remplace tout). Pour une synchronisation régulière, « Exporter les séances depuis le… » produit un fichier partiel, à partir de la date du dernier export ou import proposée par défaut, que l’on importe avec Fusionner.

Les fichiers d’export (schéma 3) sont compacts : séances Tympan détaillées dans « history » (seulement les groupes faux, avec le nombre de fois où chaque caractère a été émis), séances LCWO en tableau dans « lcwo ». Les fichiers des schémas 2 et 3 sont acceptés à l’import. Le stockage du navigateur est limité à environ 5 Mo : la taille de l’historique est affichée dans Paramètres, et si le stockage est plein, Tympan garde les séances en mémoire et propose un export immédiat.

Le bouton soleil ou lune en haut à droite bascule entre le thème sombre et le thème clair ; sans choix enregistré, Tympan suit le réglage du système.

## Utilisation sur un serveur

1. Copiez `index.html` dans le dossier servi (par exemple `/var/www/tympan`), en lecture seule :
   `chown root:root index.html && chmod 444 index.html`
2. Nginx : reprenez `deploiement/nginx-tympan.conf` (adaptez le nom de domaine et les certificats).
   Apache : copiez `deploiement/.htaccess` à côté de `index.html` (module `mod_headers` requis).
3. Après chaque mise à jour de `index.html`, lancez `python3 deploiement/maj-empreinte-csp.py` puis rechargez le serveur.

## Pourquoi le serveur ne peut pas être attaqué depuis l’application

- Le serveur ne fait que servir un fichier statique : aucun PHP, CGI, base de données ni point d’envoi. L’application ne transmet jamais rien au serveur ; tout se passe dans le navigateur.
- Les configurations n’autorisent que les requêtes GET et HEAD sur `index.html`, désactivent l’exécution de scripts côté serveur et le listage des dossiers, et renvoient 404 pour tout le reste.
- La politique de sécurité du contenu (CSP) n’autorise que le script intégré, identifié par son empreinte SHA-256, ainsi que les polices IBM Plex (Sans, Sans Condensed et Mono) de Google Fonts. Toute connexion réseau sortante, tout formulaire et tout encadrement de la page sont interdits.
- Les fichiers importés (export LCWO, sauvegardes) sont lus dans le navigateur, limités à 5 Mo, vérifiés champ par champ et affichés uniquement comme du texte : ils ne peuvent pas injecter de code.

Si vous ne voulez dépendre d’aucun service externe, hébergez les polices IBM Plex vous-même, puis remplacez les adresses Google Fonts dans `index.html` et dans la CSP.

## Faire analyser son entraînement par une IA

Dans Analyse, trois boutons copient séparément la consigne d’analyse (progression, erreurs récurrentes, adaptation de l’apprentissage, plan sur deux semaines), tous les résultats résumés, ou les séances du jour en détail, au format JSON. Collez la consigne puis les résultats dans l’assistant de votre choix. Après chaque exercice, et dans Tac au tac, « Copier les résultats » copie le détail de la séance (éléments justes, couples émis et copiés pour les faux, liste des écarts). Votre indicatif et votre locator ne sont jamais inclus.

## Icône

Le dossier `icone` contient l’icône en SVG et en PNG 180 × 180, si vous voulez la réutiliser ailleurs. Elle est déjà intégrée dans `index.html` : rien à copier sur le serveur.

## Version

Le numéro de version est affiché dans le pied de page et dans Paramètres > À propos.

## Auteur et crédits

Tympan est développé par un radioamateur, à titre personnel, bénévole et non commercial.

Tympan s’inspire très largement de LCWO (Learn CW Online, https://lcwo.net), le cours de Morse en ligne développé par Fabian Kurz, DJ5CW. Le déroulement par leçons, l’ordre des caractères de la méthode Koch et le principe de la plupart des exercices en sont repris : tout le mérite de ces idées revient à LCWO et à son auteur. Le code de Tympan a été écrit séparément et ne reprend pas celui de LCWO. Tympan sait importer l’historique exporté depuis LCWO.

La méthode Koch est due au psychologue Ludwig Koch (étude publiée en 1936). L’espacement Farnsworth porte le nom de son inventeur.

Tympan est un projet indépendant : il n’est ni affilié à LCWO ou à son auteur, ni approuvé, soutenu ou contrôlé par eux. Les noms LCWO et Learn CW Online appartiennent à leurs titulaires et ne sont cités que pour indiquer l’origine de l’inspiration et la compatibilité d’import.

## Absence de garantie

Tympan est fourni « tel quel », sans aucune garantie, expresse ou implicite, notamment d’exactitude, de fonctionnement sans erreur ou d’adéquation à un usage particulier (articles 15 et 16 de la GPL). Dans toute la mesure permise par la loi applicable, son auteur ne saurait être tenu responsable d’aucun dommage résultant de son utilisation ou de l’impossibilité de l’utiliser, y compris la perte de données d’entraînement. Les résultats et analyses, y compris celles produites par une IA à partir de l’export, sont donnés à titre indicatif.

## Licence

Copyright (C) 2026, l’auteur de Tympan. Tympan est un logiciel libre, publié sous licence GNU General Public License version 3 ou ultérieure (GPL-3.0-or-later). Vous pouvez l’utiliser, l’étudier, le modifier et le redistribuer ; toute version modifiée que vous distribuez doit rester sous la même licence, avec son code source. Le texte complet est dans le fichier `LICENSE`.

Les proverbes et extraits de poèmes intégrés sont dans le domaine public. Les polices IBM Plex, chargées depuis Google Fonts, sont distribuées sous SIL Open Font License.
