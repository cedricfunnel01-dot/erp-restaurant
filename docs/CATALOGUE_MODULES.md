# CATALOGUE DES MODULES — ERP RESTAURATION

**Projet :** ERP Restaurant  
**Version :** 1.0  
**Statut :** Document de référence — conception  
**Marché initial :** Côte d'Ivoire  
**Devise :** FCFA (XOF)

---

# 1. Objectif du catalogue

Ce document recense les modules fonctionnels de l'ERP de restauration.

Il sert à :

- Définir le périmètre fonctionnel du produit.
- Distinguer les fonctionnalités du MVP des extensions futures.
- Identifier les dépendances entre les modules.
- Empêcher l'ajout de fonctionnalités non validées.
- Préparer un développement progressif et maîtrisé.

Le catalogue constitue une référence pour le développement. Aucun module ne doit être considéré comme autorisé à être développé intégralement sans respecter le périmètre défini dans le cahier des charges.

# 2. Classification des modules

Trois catégories sont utilisées :

- **MVP :** fonctionnalités nécessaires à la première version opérationnelle.
- **Extension :** fonctionnalités prévues pour les versions suivantes.
- **Socle obligatoire :** fonctionnalités transversales indispensables dès la première version.

Une fonctionnalité classée en extension peut nécessiter une préparation technique dès le MVP, mais cela ne signifie pas qu'elle doit être développée immédiatement.

# 3. Catalogue des 27 modules

## A. Administration et gestion des accès

### Module 01 — Tableau de bord

**Priorité : MVP**

Fournir une vue adaptée au poste et aux permissions de chaque utilisateur.

Fonctionnalités :
- Tableau de bord patron et gérant.
- Indicateurs de ventes, chiffre d'affaires, dépenses et bénéfices estimés.
- Suivi des commandes et de leur état.
- Tableau de bord caisse.
- Tableau de bord production.
- Affichage des informations selon les autorisations.

### Module 02 — Gestion des utilisateurs

**Priorité : MVP**

Permettre de gérer les comptes du personnel.

Fonctionnalités :
- Création des comptes individuels.
- Activation et suspension des comptes.
- Conservation de l'historique des employés.
- Gestion des informations nécessaires à l'identification.
- Révocation des accès.

### Module 03 — Rôles et permissions

**Priorité : Socle obligatoire**

Contrôler les actions autorisées pour chaque utilisateur.

Rôles de référence :
- Patron.
- Gérant.
- Caissier.
- Serveur.
- Responsable ou employé de cuisine traditionnelle.
- Responsable ou employé de cuisine moderne.
- Barman.
- Responsable des stocks.

Fonctionnalités :
- Attribution des rôles.
- Création de rôles personnalisés.
- Permissions détaillées.
- Délégation contrôlée des autorisations du gérant.
- Protection des opérations sensibles.
- Historique des modifications de permissions.

L'administration du restaurant doit rester distincte de l'administration centrale du fournisseur de l'ERP.

## B. Gestion du restaurant et des commandes

### Module 04 — Gestion des tables

**Priorité : MVP**

Gérer les espaces et les tables du restaurant.

Fonctionnalités :
- Création et modification des tables.
- Organisation par zones.
- Définition des capacités.
- État libre ou occupé.
- Déplacement des clients.
- Fusion et division des tables ou additions.
- Gestion des sessions de consommation.
- Conservation de l'historique des opérations.

Une table, une session, une commande, une addition, une facture et un paiement sont des éléments distincts.

### Module 05 — QR codes des tables

**Priorité : MVP**

Permettre aux clients de consulter le menu et de commander depuis leur téléphone.

Fonctionnalités :
- QR code permanent associé à chaque table.
- Ouverture du menu sans compte client ni application à installer.
- Identification sécurisée de la table et de sa session active.
- Protection contre la réutilisation d'anciennes sessions.
- Aucun accès aux fonctions administratives depuis le QR code.

### Module 06 — Gestion du menu

**Priorité : MVP**

Permettre à chaque restaurant de gérer son propre menu.

Fonctionnalités :
- Création et modification des articles.
- Catégories et sous-catégories.
- Photos et descriptions.
- Prix et historique des changements.
- Unités de vente.
- Options et suppléments.
- Menus du jour.
- Affectation aux pôles de production : traditionnel, moderne et bar.

### Module 07 — Disponibilités des articles

**Priorité : MVP**

Permettre aux responsables de contrôler les articles réellement disponibles.

Fonctionnalités :
- Gestion des disponibilités par pôle.
- Disponibilités selon les périodes de service.
- Activation et désactivation des plats.
- Gestion des articles indisponibles.
- Vérification de la disponibilité au moment de l'envoi de la commande.
- Conservation du panier si un article devient indisponible.
- Proposition facultative d'une alternative configurée par le restaurant.
- Historique des changements.

Aucune substitution automatique ne doit être effectuée sans choix du client.

### Module 08 — Gestion des commandes

**Priorité : MVP**

Centraliser les commandes provenant des différents canaux.

Canaux :
- Commande client par QR code.
- Commande saisie par un serveur.
- Commande saisie à la caisse.

Fonctionnalités :
- Réception centralisée.
- Association à la bonne table et session.
- Ajout de commandes successives.
- Regroupement des consommations sur une même addition.
- Identification de l'origine de chaque commande.
- Identification de l'auteur et de l'heure.
- Traçabilité des modifications et annulations.
- Protection contre les doubles envois.
- Conservation des commandes déjà envoyées même si le téléphone du client s'éteint ou perd sa connexion.

Un panier non envoyé ne constitue pas une commande.

### Module 09 — Gestion de la production

**Priorité : MVP**

Transmettre les commandes aux équipes responsables de leur préparation.

Pôles initiaux :
- Cuisine traditionnelle.
- Cuisine moderne / fast-food.
- Bar.

Fonctionnalités :
- Routage automatique des articles vers leur pôle.
- Affichage des nouvelles commandes.
- Acceptation et mise en préparation.
- Déclaration des articles prêts.
- Confirmation de récupération et de service.
- Suivi article par article.
- Affichage sur écran ou impression selon l'équipement retenu.
- Consultation des articles prêts par les serveurs.

Un article prêt n'est pas automatiquement considéré comme servi.

### Module 10 — Gestion du service

**Priorité : MVP**

Organiser le travail des serveurs autour des tables et des commandes.

Fonctionnalités :
- Désignation d'un serveur responsable de la session.
- Possibilité pour d'autres serveurs d'aider.
- Identification des intervenants.
- Association du serveur responsable à la facture.
- Consultation de l'état des articles en production.
- Gestion des commandes complémentaires.

Tous les serveurs autorisés peuvent intervenir sur les tables, sans effacer la responsabilité initiale.

### Module 11 — Caisse et facturation

**Priorité : MVP**

Centraliser les additions, factures et opérations d'encaissement.

Fonctionnalités :
- Réception automatique des commandes.
- Calcul de l'addition sans ressaisie.
- Édition et impression des factures.
- Gestion des paiements partiels et multiples.
- Espèces, Wave, Orange Money, MTN, Moov et carte bancaire.
- Vérification des paiements par la caisse.
- Gestion des paiements en attente de confirmation.
- Déclaration de réception d'espèces par un serveur.
- Confirmation par la caisse.
- Corrections avec motif et journalisation.
- Conservation des factures originales.
- Gestion des articles non servis avant facturation.
- Clôture d'une session uniquement après régularisation et validation.

Les intégrations automatiques aux opérateurs Mobile Money sont prévues ultérieurement. La première version utilise une vérification et une saisie manuelles.

## C. Gestion des stocks et approvisionnements

### Module 12 — Gestion des stocks

**Priorité : MVP**

Suivre les quantités disponibles et les mouvements de stock.

Catégories :
- Boissons.
- Aliments.
- Ingrédients.
- Emballages.
- Consommables.

Fonctionnalités :
- Stock initial.
- Entrées et sorties.
- Déduction liée aux ventes selon les règles configurées.
- Suivi par pôle.
- Seuils d'alerte.
- Inventaires physiques.
- Comparaison entre stock théorique et stock réel.
- Gestion des écarts avec justification.
- Pertes, casse, offerts et repas du personnel.
- Gestion de plusieurs unités de mesure.

Le système doit éviter les doubles déductions entre produits préparés et matières premières.

Pour le bar :
- Vin et champagne vendus à la bouteille.
- Tournées de liqueur à portion standard.
- Prix standard de référence de 2 500 FCFA par tournée.
- Cocktails selon les articles et prix définis dans le menu.

### Module 13 — Gestion des achats

**Priorité : MVP — version simple**

Enregistrer les approvisionnements du restaurant.

Fonctionnalités :
- Enregistrement d'un achat.
- Identification des produits et quantités.
- Saisie des montants.
- Enregistrement par les responsables autorisés.
- Validation par le gérant ou le patron selon les permissions.
- Distinction entre achat commandé et marchandise reçue.
- Entrée en stock uniquement après validation de réception.
- Historique des achats.
- Justificatif facultatif.

### Module 14 — Gestion des fournisseurs

**Priorité : Extension**

Centraliser les informations des fournisseurs.

Fonctionnalités prévues :
- Fiches fournisseurs.
- Coordonnées.
- Produits fournis.
- Historique des achats.
- Historique des prix.
- Factures et justificatifs.
- Activation et désactivation des fournisseurs.

Le suivi détaillé des dettes fournisseurs et des règlements reste à définir.

### Module 15 — Recettes et coût de revient

**Priorité : Extension**

Prévoir une évolution permettant de mieux analyser les coûts des produits.

La première version ne doit pas imposer une gestion complexe des recettes au gramme près.

Le MVP privilégie :
- Le suivi des achats.
- Les sorties de stock.
- Les niveaux de stock.
- Les écarts d'inventaire.

Un moteur avancé de recettes, de quantités d'ingrédients et de calcul automatique du coût de revient pourra être ajouté ultérieurement.

## D. Gestion financière et administrative

### Module 16 — Dépenses et salaires

**Priorité : MVP pour les dépenses simples ; extension pour la gestion détaillée des salaires**

Dépenses :
- Enregistrement des dépenses.
- Catégories : eau, électricité, transport, entretien, matériel, nettoyage et petites dépenses.
- Montant en FCFA.
- Date.
- Justificatif facultatif.
- Validation selon les permissions.
- Historique.

Salaires :
- Employé concerné.
- Montant prévu.
- Montant payé.
- Paiements partiels.
- Solde restant.
- Historique des règlements.
- Accès limité aux personnes autorisées.

La gestion RH complète n'est pas prévue dans le MVP.

### Module 17 — Pertes, offerts, casse et repas du personnel

**Priorité : MVP**

Enregistrer les sorties exceptionnelles.

Fonctionnalités :
- Signalement par les responsables.
- Enregistrement officiel par les personnes autorisées.
- Quantité et motif.
- Catégorie de sortie.
- Validation.
- Déduction du stock après validation.
- Historique des opérations.

Un simple signalement ne doit jamais modifier automatiquement le stock.

### Module 18 — Rapports et statistiques

**Priorité : MVP — version essentielle**

Donner aux responsables une visibilité sur l'activité du restaurant.

Indicateurs prévus :
- Ventes.
- Chiffre d'affaires.
- Périodes.
- Produits vendus.
- Activité par pôle.
- Encaissements.
- Paiements en attente.
- Moyens de paiement.
- Annulations et remboursements.
- Stocks.
- Achats.
- Pertes.
- Dépenses.
- Salaires et dettes fournisseurs si les modules correspondants sont activés.

Le chiffre d'affaires et les encaissements doivent être distingués.

### Module 19 — Comptabilité simplifiée et exports

**Priorité : MVP pour les exports essentiels ; extension pour les fonctions avancées**

Fonctionnalités :
- Export de rapports.
- Export Excel.
- Export PDF.
- Historique des données financières.
- Synthèses par période.

La comptabilité avancée, les écritures comptables complètes et les déclarations fiscales ne font pas partie du MVP.

## E. Relation client et services complémentaires

### Module 20 — Fidélisation client

**Priorité : Extension**

Prévoir des moyens simples de faciliter la relation avec les clients.

Fonctionnalités envisagées :
- Liens vers le site du restaurant.
- Lien vers sa chaîne WhatsApp.
- Informations utiles sur le restaurant.

Pas de système complexe de points ou de compte client obligatoire dans le MVP.

### Module 21 — Promotions

**Priorité : Extension**

Permettre aux personnes autorisées de créer et gérer des promotions.

Fonctionnalités :
- Titre.
- Description.
- Produits concernés.
- Réduction en montant ou en pourcentage.
- Dates de début et de fin.
- Image.
- État de la promotion.
- Application du prix promotionnel.
- Historique.

### Module 22 — Réservations

**Priorité : Extension**

Gérer les réservations depuis le site web du restaurant.

Fonctionnalités :
- Nom du client.
- Téléphone.
- Date.
- Heure.
- Nombre de personnes.
- Confirmation.
- Refus.
- Modification.
- Suivi de l'état de la réservation.

Les réservations ne font pas partie du parcours QR de commande à table.

### Module 23 — Commandes externes

**Priorité : Extension**

Prévoir la gestion des commandes à emporter, au comptoir et en livraison.

Dans le fonctionnement initial envisagé :
- Les commandes effectuées sur le site web restent séparées de l'ERP.
- Elles ne sont pas automatiquement transmises à la production ni déduites des stocks.
- Après paiement vérifié, leur saisie dans l'ERP est manuelle.
- La production et les mouvements de stock suivent ensuite les règles internes.

Une intégration automatique pourra être étudiée ultérieurement.

### Module 24 — Réclamations clients

**Priorité : Extension**

Permettre de suivre les réclamations signalées par le personnel.

Fonctionnalités :
- Signalement par le serveur.
- Enregistrement officiel par le gérant ou le patron.
- Nature de la réclamation.
- Description.
- Date et heure.
- Serveur concerné.
- Table ou commande concernée.
- Solution apportée.
- Statut.
- Historique.

## F. Gestion multi-établissements et administration centrale

### Module 25 — Gestion multi-établissements

**Priorité : Extension**

Permettre à un propriétaire autorisé de consulter plusieurs restaurants depuis un même espace.

Fonctionnalités :
- Plusieurs établissements associés à un propriétaire.
- Données séparées par restaurant.
- Employés distincts.
- Stocks distincts.
- Caisses distinctes.
- Commandes distinctes.
- Rapports par établissement.
- Accès du gérant limité à son restaurant.

Le système ne doit pas mélanger les données des établissements.

### Module 26 — Administration centrale du fournisseur

**Priorité : Socle obligatoire pour l'exploitation commerciale ; interface progressive**

Gérer les établissements clients et le fonctionnement global de la solution.

Fonctionnalités :
- Création d'établissements.
- Activation, suspension et archivage.
- Gestion des abonnements et licences.
- Gestion des échéances.
- Activation des modules.
- Gestion des configurations.
- Suivi des versions et mises à jour.
- Assistance technique.
- Gestion des incidents.
- Suivi des sauvegardes et synchronisations.
- Journal des actions administratives.

L'accès du fournisseur aux données des restaurants doit être limité, autorisé, temporaire si nécessaire et journalisé.

## G. Sécurité et infrastructure

### Module 27 — Sécurité et infrastructure

**Priorité : Socle obligatoire dès le MVP**

Ce module constitue une exigence transversale pour tous les autres modules.

Sécurité :
- Hachage sécurisé des mots de passe.
- Authentification renforcée pour les comptes sensibles.
- Protection contre les tentatives répétées de connexion.
- Sessions sécurisées et révocables.
- Protection contre les injections SQL, XSS, CSRF et usurpations.
- Isolation stricte des données entre restaurants.
- Contrôle des permissions côté serveur.
- Protection contre la manipulation des prix et des paiements.
- Journalisation des opérations sensibles.
- Protection des secrets et données sensibles.
- Chiffrement adapté des données et communications.

Infrastructure :
- Fonctionnement local au restaurant.
- Utilisation sur ordinateur classique ou mini-PC selon l'établissement.
- Continuité des opérations essentielles en cas de coupure Internet, si le réseau local et l'électricité fonctionnent.
- Synchronisation distante lorsque la connexion est disponible.
- Sauvegardes chiffrées et externes.
- Vérification régulière de la restauration des sauvegardes.
- Gestion des mises à jour.
- Protection du serveur local.
- Séparation recommandée entre le Wi-Fi du personnel et celui des clients.

Contrôles :
- Tests de sécurité avant mise en production et avant les évolutions majeures.
- Correction des vulnérabilités critiques et élevées avant déploiement.
- Possibilité de bloquer une mise en production présentant un risque critique.
- Audit indépendant de cybersécurité selon les moyens et les étapes du projet.

# 4. Périmètre du MVP

Le MVP doit permettre à un restaurant de gérer un cycle opérationnel complet, depuis l'accueil du client jusqu'à la clôture de son addition.

Les fonctions prioritaires sont :

1. Gestion de l'établissement et de sa configuration.
2. Authentification, utilisateurs, rôles et permissions.
3. Gestion des tables et sessions.
4. QR codes et consultation du menu.
5. Gestion des articles et disponibilités.
6. Commandes QR, serveur et caisse.
7. Routage vers les pôles de production.
8. Suivi de préparation et de service.
9. Gestion des additions, factures et paiements.
10. Gestion élémentaire des stocks et achats.
11. Gestion des pertes et sorties exceptionnelles.
12. Enregistrement des dépenses.
13. Rapports essentiels.
14. Administration centrale minimale nécessaire à l'exploitation.
15. Sécurité, sauvegardes, audit et fonctionnement local.

Le MVP doit être réellement testable en conditions de restaurant. Il ne doit pas être remplacé par une simple démonstration visuelle.

# 5. Extensions prévues

Les évolutions envisagées comprennent notamment :

- Gestion avancée des fournisseurs.
- Recettes détaillées et coût de revient.
- Gestion complète des salaires et fonctions RH.
- Rapports et analyses avancés.
- Fidélisation.
- Promotions.
- Réservations.
- Commandes externes intégrées.
- Réclamations.
- Gestion multi-établissements.
- Intégrations automatiques Mobile Money.
- Comptabilité avancée.

L'ordre de réalisation sera déterminé par les besoins, les dépendances techniques, les retours des établissements et la stratégie commerciale.

# 6. Règles de dépendance entre modules

Les dépendances suivantes doivent être respectées :

- Les utilisateurs, rôles et permissions conditionnent l'accès à tous les modules.
- La configuration d'un restaurant conditionne les menus, tables et paramètres de fonctionnement.
- Les tables et sessions sont nécessaires aux commandes à table.
- Le menu et les disponibilités sont nécessaires aux commandes QR.
- Les commandes alimentent la production, le service et la caisse.
- La production et le service doivent être suivis séparément.
- La caisse dépend des commandes et des sessions.
- Les paiements doivent être vérifiés avant la clôture d'une session.
- Les stocks dépendent des achats, ventes et sorties validées.
- Les rapports dépendent de données correctement enregistrées dans les modules opérationnels.
- L'administration centrale dépend de l'identification fiable des établissements.
- La sécurité, l'audit et l'isolation des données doivent être intégrés dans tous les modules.

# 7. Règles de développement

1. Le MVP est développé avant les extensions.
2. Une fonctionnalité d'extension ne doit pas être introduite dans le MVP sans validation.
3. Les points d'extension nécessaires peuvent être préparés dans l'architecture.
4. Une fonctionnalité ne doit pas être déclarée terminée sans tests.
5. Les données historiques doivent être préservées.
6. Les modules doivent respecter les contrats et dépendances définis dans l'architecture.
7. Toute ambiguïté métier bloquante doit être soumise au responsable du projet.
8. Aucune décision métier importante ne doit être inventée par le développeur ou l'agent de programmation.

---

**Fin du document — CATALOGUE_MODULES.md**