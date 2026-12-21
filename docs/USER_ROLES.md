# USER ROLES — RÔLES ET PERMISSIONS

**Projet :** ERP Restauration  
**Version :** 1.0  
**Statut :** Document de référence — conception des accès

---

# 1. Objectif

Ce document définit les rôles, les responsabilités et les permissions des utilisateurs de l'ERP.

Son objectif est de garantir que chaque employé accède uniquement aux fonctionnalités nécessaires à son travail.

Le système doit être suffisamment flexible pour s'adapter aux organisations de différents restaurants.

Les règles d'accès doivent être appliquées côté serveur. Masquer un bouton dans l'interface ne constitue pas une protection suffisante.

# 2. Principes fondamentaux

Le système de permissions doit respecter les principes suivants :

1. Chaque employé possède un compte individuel.
2. Chaque compte est associé à un établissement.
3. Un utilisateur ne peut accéder qu'aux données de son établissement, sauf autorisation spécifique.
4. Les permissions sont attribuées selon les responsabilités.
5. Le patron conserve le contrôle principal de son établissement.
6. Le gérant peut recevoir des responsabilités déléguées par le patron.
7. Le patron peut créer des rôles personnalisés.
8. Les opérations sensibles doivent être protégées.
9. Les changements de permissions doivent être journalisés.
10. La désactivation d'un compte ne doit pas supprimer son historique.

# 3. Rôles standards

L'ERP doit proposer les rôles standards suivants :

| Rôle | Responsabilité principale |
|---|---|
| Patron | Administration et supervision complète du restaurant |
| Gérant | Gestion quotidienne selon les permissions accordées |
| Caissier | Commandes, additions, factures et paiements |
| Serveur | Service des tables et commandes |
| Responsable cuisine traditionnelle | Production et disponibilité des plats traditionnels |
| Responsable cuisine moderne | Production et disponibilité des produits modernes |
| Barman | Production et disponibilité des boissons |
| Responsable des stocks | Suivi des stocks et mouvements autorisés |

Ces rôles constituent une base. Le restaurant peut les adapter ou créer d'autres rôles.

# 4. Patron

Le patron est le responsable principal de l'établissement.

## 4.1. Permissions

Par défaut, il peut :

- Consulter le tableau de bord général.
- Consulter les ventes et rapports.
- Consulter les recettes et encaissements.
- Consulter les dépenses.
- Consulter les stocks.
- Consulter les achats.
- Gérer les utilisateurs.
- Créer et modifier les rôles.
- Attribuer les permissions.
- Gérer les tables et les zones.
- Gérer le menu et les prix.
- Gérer les promotions.
- Consulter et gérer les commandes.
- Gérer les factures et les corrections autorisées.
- Consulter les paiements.
- Gérer les paramètres de l'établissement.
- Consulter les journaux d'activité.
- Gérer les abonnements et modules accessibles selon son niveau d'administration.

## 4.2. Protection du compte patron

Le compte patron doit bénéficier d'une protection renforcée.

Les opérations sensibles doivent être soumises à une authentification adaptée.

Le patron ne doit pas pouvoir être supprimé ou rétrogradé par un simple utilisateur du restaurant.

# 5. Gérant

Le gérant assure la gestion quotidienne du restaurant.

Il n'est pas nécessairement présent dans toutes les opérations et doit pouvoir déléguer certaines tâches lorsque le patron l'autorise.

## 5.1. Permissions

Le gérant peut recevoir des permissions pour :

- Consulter les tableaux de bord.
- Consulter les ventes.
- Gérer les utilisateurs.
- Créer des rôles dans les limites autorisées.
- Gérer les tables.
- Gérer le menu.
- Gérer les disponibilités.
- Superviser les commandes.
- Valider certains achats.
- Enregistrer et valider certaines dépenses.
- Superviser les stocks.
- Consulter les rapports.
- Gérer les réclamations.
- Superviser les opérations de caisse selon les autorisations reçues.

## 5.2. Limites

Le gérant ne possède pas automatiquement toutes les permissions du patron.

Le patron doit pouvoir limiter ou retirer ses permissions.

Le gérant ne doit pas pouvoir :

- S'attribuer des permissions qu'il ne possède pas.
- Accorder à un autre utilisateur des droits supérieurs aux siens.
- Modifier les paramètres réservés au patron.
- Supprimer ou prendre le contrôle du compte patron.
- Accéder aux données d'autres établissements sans autorisation.

# 6. Caissier

Le caissier est responsable des opérations de caisse qui lui sont attribuées.

## 6.1. Permissions

- Consulter les tables et sessions actives.
- Consulter les commandes.
- Enregistrer une commande manuelle si autorisé.
- Consulter les additions.
- Générer et imprimer les factures.
- Enregistrer les paiements.
- Vérifier les paiements électroniques.
- Confirmer la réception des espèces remises par les serveurs.
- Consulter les soldes restants.
- Valider les clôtures de sessions selon les règles définies.
- Consulter son historique de caisse.

## 6.2. Restrictions

Par défaut, le caissier ne peut pas :

- Modifier les prix du menu.
- Supprimer une facture.
- Modifier silencieusement une facture déjà payée.
- Valider ses propres opérations sensibles sans contrôle lorsque celui-ci est requis.
- Modifier les permissions.
- Consulter les salaires.
- Consulter les rapports confidentiels réservés à la direction.

# 7. Serveur

Le serveur assure l'accueil et le service des clients.

## 7.1. Permissions

- Consulter les tables.
- Voir les tables libres et occupées.
- Ouvrir une session de service selon les règles autorisées.
- Se désigner comme serveur responsable d'une table.
- Consulter les commandes de ses tables.
- Ajouter des commandes manuelles.
- Consulter les états de préparation.
- Signaler les articles prêts à être récupérés.
- Confirmer le service d'un article.
- Signaler une demande de facture.
- Déclarer un paiement reçu en espèces.
- Remettre les espèces à la caisse.
- Signaler une réclamation.
- Consulter les informations nécessaires au service.

## 7.2. Restrictions

Le serveur ne peut pas automatiquement :

- Modifier les prix.
- Modifier le menu.
- Valider les paiements électroniques.
- Clôturer définitivement une session.
- Supprimer une commande déjà enregistrée.
- Modifier les factures.
- Consulter les salaires.
- Consulter les rapports financiers confidentiels.

Toute annulation ou correction doit suivre les permissions accordées.

# 8. Responsable cuisine traditionnelle

Ce rôle gère les opérations de production du pôle traditionnel.

## 8.1. Permissions

- Consulter les commandes du pôle traditionnel.
- Accepter une commande.
- Mettre un article en préparation.
- Marquer un article comme prêt.
- Consulter l'historique de production autorisé.
- Gérer la disponibilité des plats traditionnels.
- Signaler un manque de stock.
- Enregistrer une demande d'achat.
- Signaler les pertes ou la casse.

## 8.2. Restrictions

Il ne peut pas automatiquement :

- Modifier les prix.
- Consulter les paiements.
- Modifier les factures.
- Consulter les ventes globales.
- Modifier les commandes d'autres pôles.
- Valider seul les sorties de stock sensibles.

# 9. Responsable cuisine moderne

Ce rôle dispose des mêmes principes de fonctionnement que le responsable traditionnel, mais uniquement pour le pôle moderne.

## 9.1. Permissions

- Consulter les commandes du pôle moderne.
- Accepter les commandes.
- Suivre la préparation.
- Marquer les articles prêts.
- Gérer les disponibilités de son pôle.
- Signaler les ruptures de stock.
- Enregistrer les demandes d'achat.
- Signaler les pertes et la casse.

Les permissions peuvent être adaptées selon l'organisation du restaurant.

# 10. Barman

Le barman gère les boissons et les opérations du bar.

## 10.1. Permissions

- Consulter les commandes du bar.
- Suivre la préparation des cocktails.
- Marquer les boissons comme prêtes.
- Gérer la disponibilité des boissons selon ses droits.
- Consulter les informations nécessaires à la préparation.
- Signaler les ruptures.
- Enregistrer les demandes d'achat.
- Signaler les pertes, les offerts et la casse.

## 10.2. Restrictions

Le barman ne peut pas automatiquement :

- Modifier les prix.
- Valider les paiements.
- Modifier les factures.
- Consulter les rapports financiers confidentiels.
- Modifier les permissions des autres employés.

# 11. Responsable des stocks

Ce rôle assure le suivi des marchandises et des mouvements de stock.

## 11.1. Permissions

- Consulter les stocks.
- Enregistrer les entrées de marchandises.
- Préparer les inventaires.
- Enregistrer les quantités réellement comptées.
- Signaler les écarts.
- Consulter l'historique des mouvements.
- Enregistrer des demandes d'achat.
- Signaler les produits proches du seuil minimum.

## 11.2. Restrictions

Le responsable des stocks ne peut pas automatiquement :

- Valider ses propres corrections sensibles.
- Modifier les prix de vente.
- Modifier les factures.
- Consulter les salaires.
- Consulter les données financières confidentielles.

# 12. Rôles personnalisés

Le patron doit pouvoir créer des rôles personnalisés.

Exemples :

- Superviseur de salle.
- Responsable des achats.
- Responsable administratif.
- Responsable de caisse principal.
- Assistant du gérant.

Pour chaque rôle, le patron doit pouvoir :

1. Donner un nom au rôle.
2. Ajouter une description.
3. Sélectionner les permissions.
4. Modifier les permissions.
5. Désactiver le rôle si nécessaire.
6. Consulter les utilisateurs associés.

Le gérant peut également créer ou modifier des rôles uniquement si le patron lui a accordé cette permission.

Il ne peut jamais attribuer une permission qu'il ne possède pas lui-même ou qui lui est interdite par une règle supérieure.

# 13. Gestion des permissions

Les permissions doivent être organisées par modules et opérations.

Exemples :

| Module | Permission |
|---|---|
| Utilisateurs | Consulter |
| Utilisateurs | Créer |
| Utilisateurs | Modifier |
| Utilisateurs | Suspendre |
| Menu | Consulter |
| Menu | Créer un article |
| Menu | Modifier un prix |
| Commandes | Consulter |
| Commandes | Créer |
| Commandes | Annuler |
| Caisse | Enregistrer un paiement |
| Caisse | Vérifier un paiement |
| Caisse | Clôturer une session |
| Stocks | Consulter |
| Stocks | Enregistrer un mouvement |
| Stocks | Valider une correction |
| Dépenses | Enregistrer |
| Dépenses | Valider |
| Rapports | Consulter |
| Paramètres | Modifier |

Les permissions doivent être attribuées individuellement ou par groupes cohérents.

# 14. Délégation et limites hiérarchiques

Le système doit respecter une hiérarchie de délégation.

Le patron est l'autorité principale du restaurant.

Le gérant reçoit un ensemble de permissions défini par le patron.

Le gérant peut déléguer certaines permissions uniquement si :

- Le patron lui a accordé le droit de gérer les accès.
- Il possède lui-même les permissions concernées.
- Les permissions ne sont pas réservées au patron.

Un utilisateur ne peut jamais s'accorder davantage de droits à lui-même.

La suppression ou la modification d'un rôle ne doit pas entraîner une perte incontrôlée de l'historique des actions.

# 15. Journalisation des actions

Le système doit conserver une trace des opérations importantes.

Les événements à journaliser comprennent notamment :

- Connexion et déconnexion.
- Création et suspension d'un compte.
- Attribution et retrait d'une permission.
- Modification d'un prix.
- Modification du menu.
- Annulation d'une commande.
- Correction d'une facture.
- Validation d'un paiement.
- Clôture d'une session.
- Correction de stock.
- Validation d'une dépense.
- Validation d'un achat.

Chaque événement doit comporter autant que possible :

- L'utilisateur concerné.
- L'action effectuée.
- La date et l'heure.
- L'établissement.
- L'objet concerné.
- Les informations nécessaires à la compréhension du changement.

Les journaux ne doivent pas pouvoir être modifiés librement par les utilisateurs ordinaires.

# 16. Sécurité des comptes

Le système doit prévoir :

- Des mots de passe stockés sous forme de hachage sécurisé.
- Une politique de connexion adaptée.
- Une limitation des tentatives répétées.
- Une gestion sécurisée des sessions.
- La révocation des sessions d'un compte suspendu.
- Une authentification renforcée pour les comptes sensibles.
- Une protection contre l'usurpation de rôle.
- Une vérification des permissions côté serveur.

Les permissions ne doivent jamais être uniquement contrôlées dans l'interface utilisateur.

# 17. Administration centrale du fournisseur

L'administration centrale du fournisseur ERP est séparée des rôles du restaurant.

Elle peut notamment gérer :

- La création des établissements.
- La suspension d'un établissement.
- Les abonnements.
- Les licences.
- Les modules autorisés.
- Les versions du logiciel.
- Les mises à jour.
- Le support technique.
- Les incidents.

Un administrateur central ne doit pas devenir automatiquement patron ou gérant d'un restaurant.

Toute intervention technique nécessitant un accès aux données d'un établissement doit être encadrée, autorisée et journalisée.

# 18. Règles de développement

Claude doit respecter les règles suivantes :

1. Implémenter les permissions côté serveur.
2. Ne jamais se fier uniquement aux éléments visibles dans l'interface.
3. Vérifier l'établissement associé à chaque opération.
4. Empêcher toute élévation non autorisée de privilèges.
5. Prévoir des tests pour chaque permission sensible.
6. Conserver les historiques même après désactivation d'un compte.
7. Ne pas attribuer automatiquement des permissions supplémentaires.
8. Signaler toute ambiguïté avant de prendre une décision métier.

---

**Fin du document USER_ROLES.md — Version 1.0**