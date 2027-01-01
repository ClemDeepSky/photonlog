# Photonlog V2 — feuille de route

## Intégration Continuum Lab 1.6.0
- Blocage levé par la nouvelle archive Photonlog-PixInsight-web-1.6.0.zip : PDF de 7 739 522 octets et ZIP intérieur de 7 470 415 octets, SHA-1 b5c7000a78feefea9c5cfd8bda8d8956ecd5792f.
- Neuf fichiers copiés à l’identique dans public/pixinsight, sans exécuter le contenu ni extraire le ZIP intérieur ; lien natif discret ajouté au pied de l’accueil.
- Vérifié : build réussi, neuf fichiers identiques à la nouvelle archive et au résultat compilé, SHA-1/taille du ZIP et manifeste conformes, PDF de 25 pages, trois images présentes et liens relatifs valides. Sur le serveur local du résultat compilé : HTTP 200 directs sans connexion ni redirection avec octets exacts pour les neuf fichiers et /pixinsight/ via index.html ; lien public visible sur ordinateur et mobile. Comparateur conservé et vérifié statiquement, sans exécuter le contenu fourni. Déploiement et contrôle final de photonlog.app réservés au propriétaire.

## Fait
- Récapitulatif rédigé : bloc « Résumé du projet » sur la page Frames, en petit corps de texte, sans bouton de copie ni phrase explicative ; objectifs en gras, avancement en italique, détail par filtre en liste à puces, sans gras sur filtres, durées ni FWHM ; en équipe le périmètre suit le sélecteur de participant ; retiré de la fiche projet, conservé sur l’espace de travail V2 qui n’a pas de page Frames ; calculs vérifiés par tests et à l’écran.
- Bandeau commun et logo actuel sur accueil, connexion et pages intérieures ; cartes d’ajout finales et affichages adaptatifs grille/liste sur équipes, matériel, sites et projets.

- Accueil : messages conservés, sept liens « En savoir plus » vers un guide public en huit chapitres (setup, site, projet, modes, équipes, progression, qualité et présélection). Liens, captures et affichage vérifiés.
- Frames Team : progression calculée aussi depuis les brutes indexées sans lien au plan ; association selon les panneaux propres au membre ; graphique par défaut tous filtres et cercles creux pour les autres membres.
- Schéma additif : contributions, sessions, lots de poses, objectif en temps, lien brute→session. Rien de supprimé.
- Interrupteur V1/V2 dans le menu (retour arrière immédiat), navigation V2 sans « Frames ».
- Moteur de progression unique (temps d'intégration principal, poses en secondaire).
- Tableau de bord V2 orienté action, liste des projets V2.
- Espace de travail projet à onglets : Vue d'ensemble, Plan, Sessions, Qualité, Contributions (équipe), Paramètres.
- Mode manuel : sessions et lots de poses saisis.
- Mode automatique : le scan du dossier reconstruit sessions et lots.
- Activation V2 projet par projet, sans migration destructive.
- Enregistrement d'un projet : mise à jour en place des panneaux et des lignes de plan (les brutes indexées gardent leur lien).
- Coordonnées et cadrage réunis : setup hérité, panneaux empilés et Manuel/CSV avec J2000/JNow communs aux projets simples et mosaïques ; vérifiés à l'écran sans modifier les données enregistrées.
- Listes et statistiques ordinaires V1/V2 limitées aux projets personnels et aux équipes de l’utilisateur ; cinq pages vérifiées avec une session connectée. Liste Teams limitée aux appartenances et équipes créées.
- Plan commun retiré de l’affichage (Frames et rappel des objectifs) : seules les objectifs assignés à un membre sont visibles ; les 12 lignes sans membre de « test team » restent en base.
- Page Mon compte : export CSV, changement d’email et de mot de passe, photo de profil, nom d’utilisateur, suppression du compte (avec la fonction serveur associée) ; simple pastille d’avatar en haut à droite ouvrant un menu « Profil » / « Déconnexion », vérifié à l’écran sur les deux tailles.
- Guide d’utilisation déplacé dans le menu utilisateur (« Profil », « Guide d’utilisation », « Déconnexion ») ; retiré de la barre latérale et du menu mobile, vérifié à l’écran.
- Photo de profil : visible par les membres de vos équipes (droit ajouté en base) ; pas encore affichée à côté des noms dans les pages d’équipe.
- Suppression d’un compte : les équipes sont confiées au membre le plus ancien (le seul restant devient administrateur) ; une équipe n’est effacée que si plus personne n’y reste.
- « test team » : les 12 objectifs sans membre ont été supprimés de la base ; les brutes liées sont conservées.

## Ouvert (en attente de vos réponses)
- Progression principale en temps aussi pour les projets personnels (à confirmer).
- Vocabulaire FR/EN validé avant reprise des textes de toute l'application.
- Simplification de la fiche matériel (principal / complémentaire) et presets de convention de nommage.
- Qualité : brutes suspectes, accepté/rejeté, intégration exploitable (architecture prête, non implémentée).
- Contributions d'équipe : dossier et setup propres à chaque membre à exposer dans l'interface de création.
