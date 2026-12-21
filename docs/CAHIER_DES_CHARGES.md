# CAHIER DES CHARGES — ERP DE RESTAURATION

**Nom du projet :** ERP Restauration  
**Marché initial :** Côte d'Ivoire  
**Version du document :** 1.0  
**Statut :** Document de conception — à valider avant développement

---

# 1. Présentation générale

## 1.1. Objectif du projet

Développer un ERP spécialisé dans la gestion des restaurants, permettant de centraliser et de simplifier les opérations quotidiennes d'un établissement.

Le système doit notamment gérer :

- Les commandes des clients.
- Les tables et les sessions de service.
- Les serveurs et le personnel.
- La caisse et les factures.
- Les paiements.
- La préparation des commandes.
- Les stocks et les achats.
- Les dépenses.
- Les rapports et statistiques.
- L'administration de l'établissement.

Le logiciel doit être suffisamment flexible pour être commercialisé auprès de plusieurs restaurants, sans nécessiter une version indépendante du programme pour chaque établissement.

## 1.2. Principes fondamentaux

Le développement doit respecter les principes suivants :

1. Simplicité d'utilisation pour le personnel.
2. Sécurité des données et des opérations.
3. Centralisation des informations.
4. Traçabilité des actions importantes.
5. Adaptabilité aux différents types de restaurants.
6. Possibilité d'évolution sans détériorer les fonctionnalités existantes.
7. Fonctionnement local même lorsque la connexion Internet est indisponible, sous réserve que le réseau local et l'alimentation électrique fonctionnent.

## 1.3. Premier établissement pilote

Le premier établissement envisagé pour tester le logiciel est LE GARDEN, situé à Yamoussoukro, en Côte d'Ivoire.

Caractéristiques estimées :

- Environ 30 à 50 tables.
- Trois pôles : traditionnel, moderne et bar.
- Connexion Internet instable.
- Fonctionnement avec du matériel mixte.
- Identité visuelle traditionnelle.

Le développement doit toutefois permettre d'utiliser le logiciel dans d'autres restaurants ayant une organisation différente.

**Important :** LE GARDEN est un établissement pilote envisagé. Son adoption du logiciel n'est pas encore confirmée.

---

# 2. Utilisateurs et gestion des accès

## 2.1. Comptes individuels

Chaque employé doit disposer de son propre compte.

Le système doit permettre :

- La création d'un compte.
- La modification des informations.
- L'activation et la suspension d'un compte.
- La désactivation d'un ancien employé sans supprimer son historique.
- La consultation de l'historique des actions selon les permissions.

Les comptes ne doivent pas être partagés entre plusieurs employés.

## 2.2. Rôles

Le système doit prévoir des rôles de base :

- Patron.
- Gérant.
- Caissier.
- Serveur.
- Responsable cuisine traditionnelle.
- Responsable cuisine moderne.
- Barman.
- Responsable des stocks.

Le patron doit pouvoir créer des rôles personnalisés et attribuer des permissions.

Le gérant peut également administrer les accès, mais uniquement dans les limites des permissions qui lui ont été accordées.

## 2.3. Permissions

Les permissions doivent être définies par fonctionnalité et par opération.

Exemples :

- Consulter les ventes.
- Enregistrer une dépense.
- Valider un achat.
- Modifier un prix.
- Annuler une commande.
- Enregistrer un paiement.
- Consulter les salaires.
- Gérer les utilisateurs.
- Consulter les rapports.

Les opérations sensibles doivent être protégées.

Une action importante doit pouvoir être associée à l'utilisateur qui l'a effectuée.

## 2.4. Séparation des administrations

Le système doit distinguer :

- L'administration du restaurant, effectuée par le patron et les personnes autorisées.
- L'administration centrale du fournisseur ERP, qui gère les établissements, abonnements, licences, versions et assistance technique.

Un administrateur central ne doit pas disposer automatiquement d'un accès permanent et illimité aux données opérationnelles des restaurants.

---

# 3. Gestion des établissements et des abonnements

## 3.1. Gestion multi-établissements

Le système doit permettre de gérer plusieurs restaurants indépendants.

Chaque établissement doit disposer de ses propres :

- Utilisateurs.
- Tables.
- Menus.
- Commandes.
- Factures.
- Paiements.
- Stocks.
- Achats.
- Dépenses.
- Rapports.

Les données d'un restaurant ne doivent jamais être accessibles à un autre restaurant non autorisé.

## 3.2. Plans d'abonnement

Trois plans sont envisagés :

- Essentiel.
- Professionnel.
- Premium.

Les fonctionnalités accessibles dépendront du plan souscrit.

Le système doit permettre d'activer ou de désactiver des modules selon les droits de l'établissement, sans supprimer les données historiques.

Les tarifs, limites exactes et fonctionnalités de chaque plan seront définis dans un document commercial distinct.

---

# 4. Gestion des tables

## 4.1. Création des tables

Le patron ou un utilisateur autorisé doit pouvoir :

- Créer une table.
- Modifier son numéro ou son nom.
- Définir sa capacité.
- L'affecter à une zone.
- Désactiver une table.
- Consulter son état.

Les zones peuvent correspondre à la terrasse, la salle intérieure ou d'autres espaces.

## 4.2. État des tables

Le système doit afficher au minimum :

- Table libre.
- Table occupée.

L'interface doit permettre de repérer rapidement les tables en service.

## 4.3. Gestion des sessions

Une session représente le service en cours pour une table.

Le système doit distinguer clairement :

- La table.
- La session.
- Les commandes.
- L'addition.
- La facture.
- Les paiements.

Une table ne doit pas avoir plusieurs sessions actives simultanément, sauf évolution métier explicitement validée.

Le système doit permettre les déplacements, regroupements et divisions de tables, tout en conservant les historiques et les liens entre les opérations.

Une session ne peut être clôturée que lorsque :

- Le solde restant est nul.
- Tous les paiements sont vérifiés.
- La caisse a validé la clôture.

---

# 5. Commandes par QR code

## 5.1. QR code permanent

Chaque table doit posséder un QR code permanent.

Le client doit pouvoir :

1. S'installer à une table.
2. Scanner le QR code.
3. Accéder au menu du restaurant.
4. Consulter les articles disponibles.
5. Ajouter des articles à son panier.
6. Envoyer sa commande.

Le client ne doit pas avoir besoin de créer un compte ou d'installer une application.

## 5.2. Sécurité du QR code

Le QR code doit identifier la table et permettre d'accéder au parcours de commande client.

Il ne doit jamais donner accès aux fonctions administratives.

L'accès à la session doit être contrôlé par un mécanisme sécurisé et temporaire.

Après la clôture d'une session, les anciens accès ne doivent plus permettre d'envoyer des commandes dans cette session.

## 5.3. Panier et validation

Le panier n'est pas encore une commande.

Une commande existe uniquement lorsque le client l'a envoyée et que le serveur a correctement enregistré sa demande.

Avant l'envoi, le système doit vérifier :

- La disponibilité des articles.
- Les prix applicables.
- Les options obligatoires.
- La validité de la session.

Si un article devient indisponible, le panier doit être conservé, mais l'envoi doit être bloqué jusqu'à ce que le client corrige son panier.

Une alternative peut être proposée si le restaurant en a configuré une. Le remplacement ne doit jamais être automatique.

## 5.4. Commandes supplémentaires

Plusieurs clients peuvent commander pour une même table.

Le système doit également permettre au serveur d'ajouter des commandes à une session déjà ouverte.

Toutes les commandes doivent être rattachées à la même addition de table, sans mélanger les informations entre les différentes sessions.

Si le téléphone du client s'éteint ou perd sa connexion après l'envoi, la commande déjà enregistrée doit rester disponible dans le système.

Le système doit prévenir les doublons causés par un double clic ou une nouvelle tentative d'envoi.

---

# 6. Commandes prises par le personnel

Le QR code ne doit pas être le seul moyen de commander.

Le système doit permettre aux serveurs et aux utilisateurs autorisés de saisir des commandes manuellement.

Cas à prendre en charge :

- Le client n'a pas de téléphone.
- Le téléphone du client est déchargé.
- Le client n'a plus de connexion.
- D'autres personnes à la table souhaitent commander.
- Le client préfère commander directement auprès du serveur.

Le serveur doit utiliser son propre compte sur un appareil professionnel.

La caisse doit également pouvoir enregistrer une commande si ses permissions l'autorisent.

Toutes les commandes doivent être centralisées dans le système, quelle que soit leur origine.

Chaque commande doit conserver :

- Son origine.
- Sa date et son heure.
- Son auteur, lorsque disponible.
- La table et la session concernées.
- Les articles et quantités.
- Son état de traitement.

Aucune commande déjà enregistrée ne doit nécessiter une nouvelle saisie par le caissier.

---

# 7. Gestion du menu

## 7.1. Articles et catégories

Le restaurant doit pouvoir gérer lui-même son menu.

Pour chaque article, le système doit permettre de renseigner :

- Nom.
- Description.
- Photo facultative.
- Prix.
- Catégorie.
- Pôle de production.
- Unité de vente.
- Options éventuelles.
- État de disponibilité.

Le menu doit être organisé en catégories.

## 7.2. Pôles de production

Le système doit permettre de répartir les articles entre les pôles :

- Cuisine traditionnelle.
- Cuisine moderne / fast-food.
- Bar.

Cette organisation doit être configurable pour les autres restaurants.

## 7.3. Gestion des prix

Les prix doivent être gérés en FCFA pour le marché initial.

Toute modification de prix doit être réservée aux utilisateurs autorisés.

Les commandes déjà enregistrées doivent conserver le prix applicable au moment de leur validation, même si le menu change ensuite.

## 7.4. Particularités des boissons

Le système doit prendre en charge plusieurs modes de vente :

- Vente à la bouteille.
- Vente à l'unité.
- Vente au verre lorsque le restaurant l'autorise.
- Cocktails.
- Portions standardisées.

Règles déjà définies pour le bar :

- Le vin et le champagne sont vendus à la bouteille.
- Les tournées de liqueur correspondent à une portion standard.
- Une tournée coûte 2 500 FCFA dans le fonctionnement décrit pour LE GARDEN.
- Plusieurs tournées peuvent concerner des liqueurs différentes.
- Le prix est calculé selon le nombre de tournées.

Les cocktails sont vendus selon les prix définis dans le menu du restaurant.

Les recettes détaillées des cocktails seront renseignées ultérieurement.

---

# 8. Disponibilité des articles

## 8.1. Gestion par pôle

Chaque responsable doit pouvoir gérer la disponibilité des articles de son pôle selon ses permissions.

Le système doit permettre :

- D'activer un article.
- De le rendre indisponible.
- De gérer les plats du jour.
- De définir des périodes de disponibilité.
- De désactiver un article en cours de service.

## 8.2. Vérification avant commande

La disponibilité doit être vérifiée au moment de l'envoi de la commande, et pas uniquement lors de l'affichage du menu.

Un article indisponible doit être visible comme tel, mais ne doit pas pouvoir être commandé.

Le client doit être informé lorsqu'un article de son panier n'est plus disponible.

Le système doit conserver l'historique des changements de disponibilité.

---

# 9. Gestion de la production

## 9.1. Répartition automatique

Les articles commandés doivent être automatiquement transmis au pôle correspondant.

Exemples :

- Plat traditionnel vers la cuisine traditionnelle.
- Burger vers la cuisine moderne.
- Boisson vers le bar.

Une commande contenant des articles de plusieurs pôles doit être répartie correctement.

## 9.2. Suivi de préparation

Chaque article doit pouvoir suivre les états suivants :

1. Nouvelle commande.
2. Acceptée.
3. En préparation.
4. Prête.
5. Récupérée.
6. Servie.

L'état d'un article ne doit pas automatiquement modifier celui des autres articles de la même commande.

Le statut « prêt » ne signifie pas « servi ».

## 9.3. Interface de production

Chaque pôle doit disposer d'une interface simple pour :

- Voir les nouvelles commandes.
- Identifier la table concernée.
- Voir les articles et quantités.
- Mettre à jour l'état de préparation.
- Consulter les commandes en cours.

Une solution d'impression des bons peut également être prévue selon le matériel disponible.

Le serveur doit pouvoir consulter les articles prêts à être récupérés.

La gestion des temps estimés de préparation n'est pas obligatoire dans la première version.

---

# 10. Gestion des serveurs et du service

Tous les serveurs autorisés doivent pouvoir intervenir sur les tables.

Lorsqu'un serveur accueille une table, il devient le serveur responsable de la session.

D'autres serveurs peuvent intervenir pour aider au service.

Le système doit conserver :

- Le serveur responsable.
- Les autres employés intervenus.
- Les commandes prises par chaque employé.
- Les actions réalisées.

Le nom du serveur responsable doit apparaître sur les documents de facturation selon le modèle retenu.

Le système doit permettre de désigner clairement le serveur responsable, sans imposer un transfert de responsabilité à chaque intervention.

Le fonctionnement précis de la désignation du responsable sera finalisé dans le document des workflows.

---

# 11. Caisse et facturation

## 11.1. Centralisation des commandes

La caisse doit recevoir automatiquement les commandes QR et les commandes saisies par les serveurs.

Le caissier ne doit pas avoir à ressaisir les articles et les quantités.

Il doit pouvoir consulter l'addition complète de chaque table.

## 11.2. Factures

Le système doit permettre :

- De consulter l'addition.
- De générer une facture.
- D'imprimer une facture.
- D'afficher le détail des articles.
- D'afficher les quantités et prix.
- D'afficher le total.
- D'identifier la table et le serveur responsable.

Les corrections de factures doivent être autorisées uniquement aux personnes habilitées.

Une correction doit exiger un motif et conserver la facture originale dans l'historique.

Une facture déjà payée ne doit pas être modifiée silencieusement : toute régularisation doit être tracée.

## 11.3. Articles non servis

Avant la facturation définitive, le système doit permettre de traiter les articles qui n'ont pas été servis.

Le retrait ou l'annulation d'un article doit respecter les permissions et conserver une trace.

---

# 12. Gestion des paiements

## 12.1. Moyens de paiement

Le système doit prendre en charge :

- Espèces.
- Wave.
- Orange Money.
- MTN Mobile Money.
- Moov Money.
- Carte bancaire.
- Autres moyens configurables.

## 12.2. Paiements multiples et partiels

Une même addition peut être réglée par plusieurs personnes et avec plusieurs moyens de paiement.

Exemple :

- 35 000 FCFA par Wave.
- 10 000 FCFA par Wave.
- Total réglé : 45 000 FCFA.

Le système doit enregistrer chaque paiement séparément et calculer automatiquement le solde restant.

## 12.3. Vérification des paiements

Un paiement déclaré ne doit pas être considéré automatiquement comme vérifié.

Pour les paiements électroniques, la caisse doit vérifier la réception effective avant validation.

Pour les espèces, le serveur peut déclarer avoir reçu l'argent et le remettre à la caisse. Le caissier doit confirmer la réception selon le processus retenu.

Les paiements en attente doivent être clairement identifiés.

## 12.4. Clôture

La session ne peut être clôturée que lorsque le montant dû est entièrement réglé et que les paiements ont été validés par la caisse.

L'intégration automatique aux services Mobile Money pourra être étudiée dans une évolution ultérieure.

La première version peut utiliser une vérification et une saisie manuelles.

---

# 13. Gestion des stocks

## 13.1. Catégories

Le système doit permettre de gérer :

- Boissons.
- Aliments.
- Ingrédients.
- Emballages.
- Consommables.
- Autres articles configurables.

## 13.2. Stock initial

Le restaurant doit pouvoir renseigner son stock initial.

Exemple :

- Coca-Cola 33 cl : 24 unités.
- Coca-Cola 1 L : 12 unités.
- Coca-Cola canette : 18 unités.

Les unités doivent être configurables selon les produits.

## 13.3. Entrées et sorties

Le système doit enregistrer :

- Les achats reçus.
- Les ventes.
- Les pertes.
- Les produits offerts.
- La casse.
- Les repas du personnel.
- Les corrections d'inventaire.

Les entrées de stock doivent être effectuées après validation de la réception des marchandises.

Les ventes doivent entraîner les déductions correspondantes selon la configuration des articles.

Le système doit éviter les doubles déductions.

## 13.4. Responsabilités

Les responsables de pôles peuvent consulter et gérer les stocks de leur secteur selon leurs permissions.

Le patron, le gérant ou les utilisateurs autorisés peuvent consulter la situation globale.

## 13.5. Inventaires et écarts

Le système doit permettre :

- De réaliser un inventaire.
- De comparer le stock théorique au stock réel.
- De constater les écarts.
- D'enregistrer un motif.
- De conserver l'historique des corrections.

Un écart ne doit pas être automatiquement interprété comme une faute d'un employé.

La gestion doit rester simple et adaptée aux pratiques du restaurant.

---

# 14. Gestion des achats et fournisseurs

## 14.1. Achats

Un responsable autorisé doit pouvoir enregistrer un achat pour son secteur.

Le système doit distinguer :

- Achat enregistré.
- Marchandise commandée.
- Marchandise reçue.
- Réception validée.

Le stock ne doit augmenter qu'après validation de la réception.

Le gérant ou le patron peut valider les achats selon les permissions définies.

Un justificatif peut être joint lorsqu'il existe.

## 14.2. Fournisseurs

Le système doit permettre de créer des fiches fournisseurs comprenant notamment :

- Nom.
- Coordonnées.
- Produits fournis.
- Historique des achats.
- Historique des prix.
- État actif ou inactif.

Un achat doit rester possible même si le fournisseur n'a pas encore été enregistré.

La gestion des dettes fournisseurs et des règlements sera précisée avant son intégration.

---

# 15. Gestion des pertes, offerts et casse

Le système doit distinguer :

- Pertes.
- Articles offerts.
- Casse.
- Repas du personnel.

Un responsable peut signaler un événement.

L'enregistrement officiel et la validation doivent être effectués par un utilisateur autorisé.

Un simple signalement ne doit pas modifier le stock.

La sortie de stock doit intervenir après validation de l'opération.

Chaque opération doit conserver son motif, son auteur et sa date.

---

# 16. Gestion des dépenses et des salaires

## 16.1. Dépenses

Le patron et les gérants autorisés doivent pouvoir enregistrer des dépenses.

Catégories envisagées :

- Eau.
- Électricité.
- Transport.
- Entretien.
- Matériel.
- Nettoyage.
- Petites dépenses.
- Autres catégories configurables.

Chaque dépense doit comporter :

- Montant.
- Date.
- Catégorie.
- Description facultative.
- Justificatif facultatif.
- Auteur.
- État de validation.

## 16.2. Salaires

Le système doit permettre un suivi simple :

- Employé.
- Montant prévu.
- Montant payé.
- Paiements partiels.
- Solde restant.
- Historique des paiements.

Les informations salariales doivent être accessibles uniquement aux personnes autorisées.

Un module RH complet n'est pas prévu dans le périmètre initial.

---

# 17. Tableau de bord et rapports

Les tableaux de bord doivent être adaptés aux rôles et permissions.

## 17.1. Patron et gérant

Ils doivent pouvoir consulter, selon leurs droits :

- Chiffre d'affaires.
- Ventes par période.
- Ventes par article.
- Ventes par pôle.
- Encaissements.
- Paiements en attente.
- Moyens de paiement.
- Dépenses.
- Achats.
- Pertes.
- État des stocks.
- Salaires et paiements.
- Annulations et remboursements.

Le chiffre d'affaires et les encaissements doivent être présentés séparément.

## 17.2. Caisse

Le tableau de bord caisse doit faciliter :

- Le suivi des tables.
- La réception des commandes.
- La consultation des additions.
- La vérification des paiements.
- La facturation.
- La clôture des sessions.

## 17.3. Production

Les responsables de production doivent consulter les commandes de leur pôle et leur état.

## 17.4. Exports

Le système doit permettre d'exporter les rapports dans des formats courants, notamment Excel et PDF.

La comptabilité avancée et les déclarations fiscales ne sont pas prévues dans la première version.

---

# 18. Promotions et fidélisation

## 18.1. Promotions

Les utilisateurs autorisés doivent pouvoir créer des promotions comprenant :

- Titre.
- Description.
- Articles concernés.
- Prix promotionnel ou pourcentage de réduction.
- Date de début.
- Date de fin.
- Image facultative.
- État de la promotion.

Le prix promotionnel doit être appliqué correctement pendant sa période de validité.

L'historique des promotions doit être conservé.

## 18.2. Fidélisation

La première version ne doit pas intégrer un système complexe de points.

Des liens facultatifs vers le site Internet ou la chaîne WhatsApp du restaurant peuvent être affichés.

Le client n'a pas besoin de créer un compte pour commander.

---

# 19. Réservations et commandes externes

## 19.1. Réservations

Un module de réservation peut être proposé sur le site Internet du restaurant.

Il doit permettre au client de renseigner :

- Nom.
- Téléphone.
- Date.
- Heure.
- Nombre de personnes.

Le personnel autorisé doit pouvoir confirmer, refuser ou modifier une réservation.

Ce module reste distinct du parcours de commande QR.

## 19.2. Commandes externes

Les commandes à emporter, au comptoir ou en livraison doivent pouvoir être prises en compte dans les évolutions du système.

Dans le périmètre actuellement retenu, les commandes passées sur des sites externes ne sont pas transmises automatiquement à l'ERP.

Après vérification du paiement, elles peuvent être saisies manuellement par un utilisateur autorisé.

---

# 20. Réclamations

Le système doit permettre de signaler et de suivre les réclamations des clients.

Les serveurs peuvent signaler un problème.

Le gérant ou le patron autorisé peut enregistrer officiellement et suivre la réclamation.

Informations à conserver :

- Nature de la réclamation.
- Description.
- Date et heure.
- Serveur concerné.
- Table ou commande concernée.
- Solution proposée.
- État de traitement.

---

# 21. Administration centrale du fournisseur ERP

Une interface distincte doit permettre au fournisseur du logiciel de gérer :

- Les établissements.
- Les abonnements.
- Les licences.
- Les échéances.
- Les modules activés.
- Les versions du logiciel.
- Les mises à jour.
- Les incidents techniques.
- Les sauvegardes et synchronisations.
- L'assistance technique.

Les opérations administratives centrales doivent être journalisées.

L'accès aux données des restaurants doit être limité, autorisé et traçable.

---

# 22. Exigences techniques et disponibilité

## 22.1. Architecture locale et cloud

Le logiciel doit être conçu pour fonctionner avec une architecture local-first.

Le restaurant doit pouvoir utiliser son ERP sur un ordinateur classique ou un mini-PC faisant office de serveur local.

Le réseau local doit continuer à fonctionner lorsque la connexion Internet est interrompue, à condition que le matériel, l'alimentation électrique et le réseau local soient disponibles.

Le cloud doit notamment servir à la sauvegarde, à la synchronisation et à l'administration centrale selon l'architecture retenue.

## 22.2. Synchronisation

La synchronisation doit être conçue pour éviter :

- La perte de commandes.
- Les doublons.
- Les conflits de données.
- Les incohérences de stock.
- Les divergences de paiement.

Les règles précises de synchronisation seront définies dans le document d'architecture.

## 22.3. Sauvegardes

Le système doit prévoir :

- Des sauvegardes régulières.
- Des sauvegardes chiffrées.
- Une copie externe au restaurant.
- Des procédures de restauration.
- Des tests réguliers de restauration.

Une sauvegarde ne doit pas être considérée comme fiable tant que sa restauration n'a pas été vérifiée.

---

# 23. Sécurité

La sécurité doit être intégrée dès la conception.

Le système doit notamment prévoir :

- Le hachage sécurisé des mots de passe.
- Une authentification adaptée aux rôles sensibles.
- Une protection contre les tentatives répétées de connexion.
- Une gestion sécurisée des sessions.
- La révocation des sessions.
- Une protection contre les injections SQL.
- Une protection contre les attaques XSS et CSRF.
- Une séparation stricte des données entre restaurants.
- Une protection contre l'élévation de privilèges.
- Une vérification des prix et paiements côté serveur.
- Une gestion sécurisée des secrets.
- Une journalisation des opérations sensibles.
- Le chiffrement des sauvegardes.
- Des tests de sécurité avant mise en production.

Les accès administratifs ne doivent pas être exposés inutilement sur Internet.

Le Wi-Fi du personnel doit être séparé de celui des clients lorsque l'infrastructure le permet.

Les failles critiques et élevées doivent être corrigées avant le déploiement en production.

Un audit de sécurité indépendant est souhaité avant la commercialisation à grande échelle.

---

# 24. Évolutivité et compatibilité

Le système doit être conçu pour recevoir de nouvelles fonctionnalités sans devoir reconstruire l'ensemble du logiciel.

Les principes suivants doivent être respectés :

- Architecture modulaire.
- Identifiants stables.
- Migrations de base de données versionnées.
- Conservation des données historiques.
- Gestion des versions.
- Tests de non-régression.
- Compatibilité entre modules.
- Sauvegardes avant les migrations importantes.
- Possibilité de revenir à une version précédente du code sans supposer qu'une migration de base de données peut être annulée automatiquement.

Toute modification d'une fonctionnalité existante doit être précédée d'une vérification de ses dépendances.

Les extensions futures doivent être préparées raisonnablement, sans créer inutilement des modules ou des tables qui ne servent pas encore.

---

# 25. Périmètre de la première version (MVP)

La première version doit se concentrer sur les fonctionnalités indispensables au fonctionnement quotidien d'un restaurant.

## 25.1. Fonctionnalités prioritaires

- Gestion des établissements.
- Authentification et permissions.
- Gestion des utilisateurs.
- Gestion des tables et sessions.
- QR code par table.
- Menu numérique.
- Disponibilité des articles.
- Commandes QR.
- Commandes manuelles par serveur.
- Centralisation des commandes.
- Répartition vers les pôles de production.
- Suivi de préparation.
- Gestion de la caisse.
- Facturation.
- Paiements multiples et partiels.
- Vérification des paiements.
- Clôture des sessions.
- Gestion simple des stocks.
- Enregistrement des achats et réceptions.
- Dépenses principales.
- Tableau de bord et rapports essentiels.
- Sauvegardes et synchronisation adaptées à l'architecture retenue.
- Sécurité et traçabilité.

## 25.2. Fonctionnalités à développer ultérieurement ou à confirmer

- Intégrations automatiques Mobile Money.
- Comptabilité avancée.
- Gestion RH complète.
- Fidélisation avancée.
- Gestion avancée des fournisseurs et dettes.
- Commandes externes automatisées.
- Gestion avancée des recettes et coûts de revient.
- Estimation des temps de préparation.
- Fonctionnalités commerciales supplémentaires.

Ces éléments ne doivent pas être ajoutés au MVP sans décision explicite.

---

# 26. Règles de développement et validation

Claude, en tant qu'assistant de développement, doit respecter les règles suivantes :

1. Lire les documents de référence avant de commencer une tâche.
2. Ne pas inventer de règles métier.
3. Ne pas modifier l'architecture sans autorisation.
4. Ne pas ajouter de fonctionnalités hors périmètre.
5. Ne pas supprimer des données ou des fonctionnalités existantes sans autorisation.
6. Développer une fonctionnalité à la fois.
7. Présenter un plan avant les modifications importantes.
8. Tester les fonctionnalités développées.
9. Signaler les erreurs et les ambiguïtés.
10. Expliquer les fichiers modifiés et les résultats des tests.
11. Attendre la validation avant de passer à une étape importante suivante.

En cas de contradiction entre les documents, Claude doit signaler le problème et attendre une décision.

---

# 27. Points restant à préciser

Les éléments suivants ne doivent pas être inventés pendant le développement :

- La stack technique définitive.
- Le choix précis de la base de données et de son fonctionnement local.
- Les mécanismes détaillés de synchronisation.
- Les règles définitives de désignation du serveur responsable.
- Les règles de transfert et de fusion des additions.
- Les modèles définitifs de facture et de bon de production.
- Les détails des recettes et stocks de préparation.
- La gestion des dettes fournisseurs.
- Les règles de remboursement.
- Les tarifs et limites des abonnements.
- Les modalités de confirmation des réservations.
- Les détails des notifications.
- Les règles précises de conservation des données.

Ces décisions seront documentées dans les fichiers spécialisés du projet avant leur développement.

---

**Fin du cahier des charges — Version 1.0**