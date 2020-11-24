# Qu'est-ce que c'est ?

La plateforme **AssoBook** un système de communication adhérant - association permettant aux adhérents de trouver une association qui leur corresponds, et aux associations de trouver des adhérents réellement motivés.

# Description du projet

La plateforme fera office de "réseau social" pour les associations : Les utilisateurs pourront renseigner leurs préférences et trouver des associations en fonction de ces dernières. 

Vous pourrez suivre l'actualité des associations qui vous intéressent 

## Partie Bénévole :

Les bénévoles peuvent définir des critères et des préférences pour pouvoir ne voir que les associations qui les intéressent éventuellement. 

Ils pourront également renseigner leur localité sur une map et voir les associations autour d'eux pour les contacter plus facilement.

Par exemple, lors de son inscription sur notre plateforme, l'utilisateur pourra sélectionner dans un premier temps ses préférences ( ex : sur le football ), il pourra ensuite suivre sur une carte toutes les associations en rapport avec le football au alentours.

## Partie Associations :

Les associations disposeront d'un véritable endroit où poster toutes leurs actualités.

Ils auront à disposition d'un tchat pour communiquer avec les bénévoles. Une cagnotte pourra être mise en place par leur soin pour être soutenus financièrement dans leur futurs projet.

Toute leur vie associative pourra-t-être gérée depuis notre plateforme.

# Description fonctionnelle et technique

Pour mettre en place ce projet, nous utiliserons SYMFONY en version 5.x, HTML 5, CSS3, Javascript comprenant les librairies Jquery, webpack, Bootstrap.

Notation en anglais

## Détails des fonctionnalités à mettre en place

- **Authentification (S1)**
- **Association**
- **Bénévole**
    - [ ]  Rejoindre et/ou suivre une/des association(s)**(S1)**
    - [ ]  Pouvoir discuter avec les membres d'une association (Espace libre) **(S2)**
    - [ ]  Proposition d'association en fonction de ses goûts **(S1)**
    - [ ]  Système de recherche d'association avec des filtres (sans forcement passer par ses goûts)**(S1)**
    - [ ]  Recommander une association (partager, système de suggestion) **(S1)**
    - [ ]  Commentaire : Envoie directe puis les modérateurs feront un tour pour vérifier afin de supprimer le commentaire et avertir l'utilisateur. **(S1)**

- **Général**
    - [ ]  Système discussion instantanée entre bénévole et dirigeant asso **(S2)**

# Rétro-planning (à faire sous gantt project ou autre)

- Creation archive → 1j **(S1)**
- Création BDD et MCD → 4j **(S1)**
- Authentification → 5j (à voir en fonction acception bundle ou non)
- Gestion du profil → 6j
- Gestion du profil Adhérant → 6j
- Lister les associations autour de nous (système de mapping) → 5j
- Systeme de suggestion (tag etc)  → 7j
- Système de cagnotte (Paypal, soit Stripe) → 7j
- Rejoindre ou suivre une association → 3j
- Pouvoir discuter avec les membres d'une association (espace commentaire) → 3j
- Partage une association → 0,5j
- Poster un commentaire et modération de l'assocation → 3j
- Tchat user/asso → 5/6j
- Gestion de l'association →