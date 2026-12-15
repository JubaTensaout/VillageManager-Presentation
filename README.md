# VillageManager

**Application de bureau pour gérer les finances d'un comité de village ou d'une association locale — simplement, sans Internet, et avec des données chiffrées.**

VillageManager réunit au même endroit les adhérents, les cotisations, les dons, les amendes, les activités et les dépenses. Le trésorier suit en un coup d'œil ce qui est payé, ce qui reste à collecter et l'état des finances, puis édite un bilan PDF prêt pour l'assemblée. Tout fonctionne en local : aucune connexion n'est nécessaire une fois l'application installée.

![VillageManager — suivi des cotisations annuelles](captures/02-cotisations.png)

> **Logiciel propriétaire — Windows 10 / 11**
>
> Ce dépôt public présente le produit et ses fonctionnalités. Il n'autorise pas la copie, la modification, la décompilation, la redistribution ni la commercialisation du logiciel.

---

## Sommaire

- [En bref](#en-bref)
- [Fonctionnalités](#fonctionnalités)
- [Sécurité des données](#sécurité-des-données)
- [Sauvegardes et restauration](#sauvegardes-et-restauration)
- [Licences et activation](#licences-et-activation)
- [Technologies](#technologies)
- [Compatibilité](#compatibilité)
- [Données et confidentialité](#données-et-confidentialité)
- [Licence et distribution](#licence-et-distribution)
- [Assistance](#assistance)

---

## En bref

- **Pour qui :** comités de village, associations et petites structures qui gèrent des cotisations et une caisse commune.
- **Pensé pour les non-informaticiens :** interface claire en français, recherche rapide, actions guidées.
- **Hors ligne :** les données restent sur l'ordinateur, sans dépendre d'Internet ni d'un service externe.
- **Sécurisé :** base de données entièrement chiffrée, verrouillage automatique, sauvegardes automatiques.
- **Multi-exercices :** navigation d'une année à l'autre, de l'installation jusqu'à dix ans plus tard.

---

## Fonctionnalités

### Tableau de bord

Vue d'ensemble de la situation financière : cotisations, dons, amendes et activités, avec les recettes, les dépenses et le solde. La liste des impayés à relancer et un résumé financier sont accessibles en un clic.

### Citoyens et adhérents

Registre complet des adhérents avec recherche rapide par nom, prénom ou famille. Chaque fiche indique le lien de famille, le téléphone et la dette totale. L'application gère un grand nombre d'adhérents, détecte les doublons, met en forme les noms automatiquement et suit le statut (actif, parti, décédé).

![Registre des citoyens](captures/01-citoyens.png)

### Cotisations annuelles

Le montant de la cotisation se fixe par année. Pour chaque adhérent, l'application affiche le statut « à jour » ou « impayé », le total perçu et le reste à collecter (voir l'illustration en haut de page). L'encaissement se fait en quelques clics, avec édition d'un reçu si besoin.

### Dons

Enregistrement des dons en argent ou en matériel, avec valeur estimée pour les dons matériels, et total valorisé de l'exercice.

![Registre des dons](captures/03-dons.png)

### Amendes

Suivi des amendes par motif, avec montant, date et état (payée ou en attente).

### Activités et cotisations spéciales

Création d'activités ou d'appels à contribution, affectés à tous les adhérents ou à une sélection. L'application suit les participants, le montant par participant, le total collecté et la progression.

![Activités et cotisations spéciales](captures/05-activites.png)

### Dépenses et bilan financier

Enregistrement des dépenses par année et génération d'un bilan financier PDF détaillé, prêt à être présenté par le trésorier lors de l'assemblée : total des recettes, des dépenses et solde, graphiques de répartition, classement des familles les plus contributrices et comparaison entre montants attendus et collectés.

![Bilan financier de l'exercice](captures/06-stats.png)

### Interface

Thème clair et thème sombre, mode « assemblée » pour afficher le bilan en grand, raccourcis clavier et navigation d'une année à l'autre.

---

## Sécurité des données

La protection des données des adhérents est au cœur de l'application.

- **Base entièrement chiffrée :** les données ne sont jamais stockées en clair sur le disque. Elles ne sont déchiffrées qu'en mémoire, pendant l'utilisation.
- **Chiffrement lié à l'ordinateur :** le fichier de données est illisible sur une autre machine.
- **Emplacement discret :** le dossier des données n'est pas exposé dans l'interface.
- **Détection d'altération :** l'application repère une modification externe du fichier de données.
- **Verrouillage automatique** après une période d'inactivité réglable, et **changement de mot de passe** depuis les paramètres.

![Paramètres : sécurité et sauvegardes](captures/08-parametres.png)

---

## Sauvegardes et restauration

- **Sauvegardes automatiques** à chaque ouverture **et** fermeture de l'application, pour ne pas perdre le travail de la journée.
- **Historique conservé** : toutes les copies du jour, puis une copie par jour sur trente jours.
- **Copies de sécurité** réalisées juste avant toute opération sensible (comme une restauration).
- **Indicateur « Dernière sauvegarde »** qui prévient si aucune copie récente n'existe.
- **Restauration depuis l'application** : il suffit de choisir une copie par sa date et de cliquer sur « Restaurer ».
- **Copies chiffrées** et vérification de l'intégrité de la base.

---

## Licences et activation

VillageManager est distribué avec un système de licence signée :

- **Essai de 8 jours**, puis licence de longue durée après activation.
- Licence **liée au premier ordinateur** sur lequel elle est activée.
- Fichiers de livraison **chiffrés et à usage unique**.

---

## Technologies

- **Python** — langage principal.
- **PySide6 / Qt** — interface graphique.
- **SQLite** — base de données locale.
- **ReportLab** — bilans et reçus PDF.
- **Matplotlib** / **NumPy** — graphiques et calculs statistiques.
- **Pillow** — traitement d'images.
- **cryptography** / **argon2-cffi** — chiffrement et hachage des mots de passe.
- **Nuitka** — compilation du logiciel client (code compilé en C, difficile à décompiler).
- **PyInstaller** — génération de l'outil administrateur.
- **GitHub Actions** — compilation Windows automatisée et publication.

Les versions exactes des dépendances sont définies par les fichiers de configuration du projet et peuvent évoluer.

---

## Compatibilité

- **Système :** Windows 10 et Windows 11.
- **Type :** application de bureau.
- **Stockage :** base de données locale chiffrée.
- **Internet :** non nécessaire pour l'utilisation courante.

Les performances dépendent de l'ordinateur et de la taille de la base de données.

---

## Données et confidentialité

L'application peut contenir des informations personnelles et financières sur les adhérents. L'organisme utilisateur doit limiter l'accès à l'ordinateur, utiliser des mots de passe robustes, protéger ses sauvegardes et respecter les règles applicables en matière de protection des données personnelles. Avant de publier une capture d'écran, vérifiez qu'elle ne contient aucune donnée réelle identifiable (les captures de ce dépôt utilisent des données fictives).

---

## Licence et distribution

VillageManager est un logiciel propriétaire distribué commercialement. Sauf autorisation écrite du titulaire des droits, aucune disposition de ce dépôt ne donne le droit de copier, redistribuer, modifier, décompiler, vendre, louer ou sous-licencier le logiciel, ni de réutiliser ses éléments dans un autre produit. Les conditions applicables sont celles du contrat ou de la licence remis avec la version distribuée.

---

## Assistance

Pour toute question sur l'utilisation, la distribution ou une demande de démonstration :

- **Contact :** jubatensaout23@gmail.com
- **Projet :** VillageManager
