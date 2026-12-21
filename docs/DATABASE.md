# DATABASE.md
# STRUCTURE ET ORGANISATION DE LA BASE DE DONNÉES
## ERP spécialisé dans la restauration

**Statut :** Document de conception  
**Projet :** ERP Restauration  
**Marché initial :** Côte d'Ivoire  
**Devise principale :** Franc CFA (FCFA)  
**Document de référence :** VISION.md, CAHIER_DES_CHARGES.md, USER_ROLES.md, WORKFLOW.md et ARCHITECTURE.md.

---

# 1. OBJECTIF DU DOCUMENT

Ce document définit les règles de conception et d'organisation des données de notre ERP.

La base de données doit permettre de gérer plusieurs établissements de restauration dans un même système, tout en garantissant une séparation stricte de leurs informations.

Elle doit également permettre :

- Une gestion fiable des commandes et des paiements.
- Une gestion des utilisateurs et des permissions.
- Un suivi des stocks et des mouvements.
- Une conservation des historiques.
- Une synchronisation entre le système local et le cloud.
- L'ajout progressif de nouveaux modules.
- La protection contre la perte, la modification abusive ou l'accès non autorisé aux données.

La structure doit être suffisamment solide pour accompagner le développement du produit pendant plusieurs années, sans créer une complexité inutile pour le MVP.

# 2. PRINCIPES FONDAMENTAUX

## 2.1. Séparation des établissements

Chaque restaurant possède ses propres données.

Un établissement ne doit jamais pouvoir consulter, modifier ou supprimer les données d'un autre établissement.

Toutes les données appartenant à un restaurant doivent être associées à son identifiant unique (`restaurant_id`), lorsque cela est applicable.

Cette règle doit être appliquée dans :
- La base de données.
- Les requêtes.
- Les API.
- Les permissions.
- Les opérations de synchronisation.

La séparation des données ne doit jamais dépendre uniquement de l'interface utilisateur.

## 2.2. Identification unique

Chaque enregistrement important doit posséder un identifiant unique.

Les identifiants doivent être conçus pour fonctionner dans un environnement local et cloud, avec plusieurs établissements.

Les UUID peuvent être utilisés comme solution de référence, sous réserve de validation du choix technique final.

La génération des identifiants doit permettre de créer des enregistrements localement, même sans connexion Internet.

## 2.3. Conservation des historiques

Les opérations importantes doivent conserver leur historique.

Exemples :
- Modification d'un prix.
- Annulation d'une commande.
- Correction d'une facture.
- Validation d'un paiement.
- Modification d'un stock.
- Changement de permission.
- Désactivation d'un utilisateur.

Une opération importante ne doit pas être effacée silencieusement.

Les corrections doivent être traçables et associées à leur auteur, leur date et leur motif lorsque nécessaire.

## 2.4. Gestion des dates et heures

Chaque opération importante doit enregistrer sa date et son heure.

Le système doit distinguer :
- La date de création.
- La date de dernière modification.
- La date réelle de l'opération métier, lorsque différente.

Les dates doivent être stockées dans un format cohérent permettant la synchronisation entre plusieurs systèmes.

L'affichage doit utiliser le fuseau horaire de l'établissement.

## 2.5. Gestion de la monnaie

La devise principale du marché initial est le FCFA.

Les montants doivent être enregistrés dans un format numérique exact, sans utiliser de nombres flottants susceptibles de provoquer des erreurs d'arrondi.

La devise doit pouvoir être identifiée dans les données financières afin de permettre une éventuelle extension à d'autres pays.

# 3. ORGANISATION GÉNÉRALE DES DONNÉES

La base de données sera organisée autour des domaines suivants :

1. Établissements et abonnements.
2. Utilisateurs, rôles et permissions.
3. Configuration et modules.
4. Tables et sessions.
5. Menu et produits.
6. Commandes et production.
7. Additions, factures et paiements.
8. Stocks, achats et fournisseurs.
9. Dépenses et salaires.
10. Pertes, offerts et réclamations.
11. Promotions et réservations.
12. Rapports et historiques.
13. Synchronisation et sauvegardes.

Chaque domaine doit être organisé de manière cohérente, avec des relations claires entre les données.

# 4. ÉTABLISSEMENTS ET GESTION MULTI-RESTAURANTS

## 4.1. Table logique : restaurants

Informations principales :
- Identifiant du restaurant.
- Nom commercial.
- Nom légal, si disponible.
- Adresse.
- Ville.
- Pays.
- Téléphone.
- Adresse e-mail.
- Devise.
- Fuseau horaire.
- Identité visuelle.
- Statut : actif, suspendu ou archivé.
- Date de création.

## 4.2. Abonnements

Chaque restaurant possède un abonnement associé à son offre commerciale.

Informations :
- Restaurant concerné.
- Plan : Essentiel, Professionnel ou Premium.
- Date de début.
- Date de fin ou prochaine échéance.
- Statut de l'abonnement.
- Historique des changements de plan.

Les droits d'utilisation doivent dépendre du plan souscrit et des modules autorisés.

La suspension d'un abonnement ne doit pas provoquer la suppression des données du restaurant.

## 4.3. Configuration des établissements

Chaque restaurant doit pouvoir posséder ses propres paramètres :

- Nombre et organisation des tables.
- Zones du restaurant.
- Pôles de production.
- Moyens de paiement activés.
- Paramètres de facturation.
- Paramètres d'impression.
- Modules activés.
- Informations de contact.

Les configurations d'un établissement ne doivent pas modifier celles des autres.

# 5. UTILISATEURS, RÔLES ET PERMISSIONS

## 5.1. Utilisateurs

Informations principales :
- Identifiant utilisateur.
- Nom et prénom.
- Adresse e-mail ou identifiant de connexion.
- Mot de passe sous forme de hash sécurisé.
- Statut du compte.
- Date de création.
- Dernière connexion.

Les mots de passe ne doivent jamais être stockés en clair.

## 5.2. Association des utilisateurs aux restaurants

Un utilisateur doit être associé à un ou plusieurs établissements uniquement lorsque les autorisations prévues le permettent.

Informations :
- Identifiant utilisateur.
- Identifiant restaurant.
- Statut de l'association.
- Date d'affectation.

Les accès doivent être limités aux établissements autorisés.

## 5.3. Rôles et permissions

La structure doit permettre :
- Les rôles prédéfinis.
- La création de rôles personnalisés.
- L'attribution de permissions individuelles.
- La délégation de certaines responsabilités au gérant.
- La modification des permissions par les personnes autorisées.

Les rôles et permissions doivent être associés à leur établissement lorsqu'ils sont propres à celui-ci.

Les autorisations doivent être contrôlées côté serveur.

## 5.4. Historique des employés

La désactivation d'un employé ne doit pas supprimer son historique.

Ses anciennes opérations doivent rester associées à son compte :
- Commandes.
- Paiements enregistrés.
- Mouvements de stock.
- Dépenses.
- Modifications.
- Actions administratives.

# 6. CONFIGURATION DES MODULES

La base doit permettre d'activer ou de désactiver les modules selon :

- Le plan d'abonnement.
- Les modules autorisés par l'administration centrale.
- Les choix de configuration du restaurant.

Une table logique de configuration doit associer :
- Le restaurant.
- Le module.
- Son état d'activation.
- La date de modification.
- L'utilisateur ayant effectué la modification.

Les dépendances entre modules doivent être contrôlées.

Désactiver un module ne doit jamais supprimer les données qu'il a déjà produites.

# 7. TABLES ET SESSIONS DE SERVICE

## 7.1. Tables physiques

Informations :
- Identifiant.
- Restaurant.
- Nom ou numéro de table.
- Zone.
- Capacité.
- Statut.
- QR code associé.
- Date de création.

## 7.2. Sessions de table

Une session représente une période de service ouverte pour une table.

Elle doit être distincte de la table physique.

Informations :
- Identifiant de session.
- Restaurant.
- Table concernée.
- Serveur responsable initial.
- Date d'ouverture.
- Date de clôture.
- Statut.
- Utilisateur ayant ouvert la session.

Une table ne doit pas posséder plusieurs sessions actives simultanément, sauf règle métier explicitement validée.

La fermeture d'une session doit respecter les règles de facturation et de paiement.

Les anciennes sessions doivent rester consultables.

## 7.3. QR codes

Chaque table possède un QR code permanent.

Le QR code doit permettre d'identifier la table et d'accéder au parcours de commande autorisé.

Il ne doit jamais donner accès aux fonctions administratives.

Les jetons temporaires de commande doivent être sécurisés, limités dans leur portée et renouvelables.

La clôture d'une session doit empêcher l'utilisation de son ancien contexte de commande.

# 8. MENU ET PRODUITS

## 8.1. Catégories

Chaque restaurant peut créer ses propres catégories.

Exemples :
- Plats traditionnels.
- Plats modernes.
- Fast-food.
- Boissons.
- Cocktails.
- Vins et champagnes.
- Desserts.

## 8.2. Produits

Informations :
- Identifiant du produit.
- Restaurant.
- Nom.
- Description.
- Catégorie.
- Pôle responsable.
- Prix de vente.
- Devise.
- Photo éventuelle.
- Unité de vente.
- Statut actif ou archivé.
- Historique des prix.

Le prix appliqué à une commande doit être conservé dans la ligne de commande.

Une modification ultérieure du prix du menu ne doit pas modifier les anciennes commandes.

## 8.3. Disponibilités

La disponibilité doit pouvoir être gérée par produit et par période.

Informations :
- Produit.
- Pôle concerné.
- Période de disponibilité.
- Statut disponible ou indisponible.
- Date de modification.
- Utilisateur responsable.

Les périodes peuvent notamment correspondre au matin, au midi ou au soir.

Le système doit conserver un historique des changements importants.

# 9. COMMANDES ET PRODUCTION

## 9.1. Commandes

Une commande doit être associée :
- À un restaurant.
- À une session de table, lorsque applicable.
- À son origine : QR, serveur ou caisse.
- À son auteur lorsque celui-ci est identifié.
- À une date et une heure.
- À son statut.

Les commandes prises par différents canaux doivent pouvoir être regroupées dans la même session de table.

## 9.2. Lignes de commande

Chaque ligne doit conserver :
- Le produit concerné.
- Le nom du produit au moment de la commande.
- La quantité.
- Le prix unitaire appliqué.
- Les éventuelles options.
- Le montant total.
- Le pôle de production.
- Le statut de préparation.

Les lignes doivent rester identifiables individuellement.

Une commande envoyée ne doit pas disparaître à cause de l'extinction du téléphone du client.

Les paniers non envoyés ne doivent pas être considérés comme des commandes confirmées.

## 9.3. Production

Les commandes doivent être réparties selon les pôles :
- Cuisine traditionnelle.
- Cuisine moderne et fast-food.
- Bar.

La structure doit permettre de suivre l'avancement de chaque article.

Statuts possibles :
- Nouvelle.
- Acceptée.
- En préparation.
- Prête.
- Récupérée.
- Servie.

Un article marqué prêt ne doit pas être automatiquement considéré comme servi.

Les changements de statut doivent être traçables.

# 10. ADDITIONS, FACTURES ET PAIEMENTS

## 10.1. Additions

L'addition regroupe les commandes d'une session de table.

Elle doit permettre :
- L'ajout de nouvelles commandes.
- Le calcul du montant total.
- Le suivi des articles.
- La prise en compte des corrections autorisées.
- La préparation de la facturation.

## 10.2. Factures

Chaque facture doit posséder un identifiant unique et conserver :
- Le restaurant.
- La session concernée.
- Le serveur responsable.
- Les articles facturés.
- Les quantités.
- Les prix appliqués.
- Le montant total.
- La date d'émission.
- Le statut.

Une facture émise ne doit pas être modifiée silencieusement.

Toute correction doit conserver une trace de la facture originale, de la correction, de son auteur et de son motif.

## 10.3. Paiements

Un paiement doit être enregistré séparément de la facture.

Informations :
- Identifiant du paiement.
- Restaurant.
- Facture concernée.
- Montant.
- Moyen de paiement.
- Date.
- Auteur de la déclaration.
- Utilisateur ayant vérifié le paiement.
- Statut.

Moyens de paiement prévus :
- Espèces.
- Wave.
- Orange Money.
- MTN Mobile Money.
- Moov Money.
- Carte bancaire.
- Autres moyens configurables.

Le système doit accepter plusieurs paiements pour une même facture.

Exemple : une facture de 45 000 FCFA peut être réglée par 35 000 FCFA via Wave et 10 000 FCFA en espèces.

Les paiements déclarés mais non vérifiés doivent rester en attente.

La validation du paiement doit être réservée aux utilisateurs autorisés.

Le montant payé, le montant restant et les éventuels trop-perçus doivent être calculés de manière fiable.

La clôture d'une session doit respecter les conditions de paiement et de validation définies dans WORKFLOW.md.

# 11. GESTION DES STOCKS

## 11.1. Articles de stock

Informations :
- Identifiant.
- Restaurant.
- Nom.
- Catégorie.
- Unité de gestion.
- Pôle responsable.
- Seuil d'alerte éventuel.
- Statut.

Les articles peuvent représenter :
- Boissons.
- Aliments.
- Ingrédients.
- Emballages.
- Consommables.

## 11.2. Mouvements de stock

Le stock ne doit pas être uniquement un nombre modifiable manuellement.

Chaque variation doit pouvoir être expliquée par un mouvement.

Types de mouvements :
- Stock initial.
- Réception d'achat.
- Sortie liée à une vente.
- Perte.
- Casse.
- Produit offert.
- Repas du personnel.
- Correction d'inventaire.
- Autre mouvement autorisé.

Informations :
- Article.
- Quantité.
- Type de mouvement.
- Date.
- Auteur.
- Motif éventuel.
- Référence à l'opération d'origine.

Le système doit permettre de retrouver l'historique complet du stock.

## 11.3. Inventaires

Les inventaires doivent permettre :
- L'enregistrement des quantités constatées.
- La comparaison avec les quantités théoriques.
- Le calcul des écarts.
- La justification des écarts.
- La validation par une personne autorisée.

Une correction de stock doit créer un mouvement traçable.

Les petites pertes normales ne doivent pas être automatiquement interprétées comme une faute du personnel.

## 11.4. Prévention des doubles déductions

Une même vente ne doit pas entraîner plusieurs déductions pour un même article de stock.

La logique de déduction doit être définie selon le type d'article et son mode de gestion.

Les recettes détaillées au gramme près ne sont pas obligatoires pour le MVP.

# 12. ACHATS ET FOURNISSEURS

## 12.1. Fournisseurs

Informations :
- Nom.
- Contact.
- Téléphone.
- Adresse.
- Produits fournis.
- Statut actif ou inactif.
- Historique des achats.

Un achat doit pouvoir être enregistré même si le fournisseur n'est pas encore présent dans la liste.

## 12.2. Achats

Informations :
- Restaurant.
- Fournisseur éventuel.
- Articles achetés.
- Quantités.
- Prix.
- Montant total.
- Date.
- Auteur.
- Statut.
- Validation de réception.

Un achat commandé ne doit pas augmenter automatiquement le stock.

Le stock augmente après validation de la réception réelle.

La gestion des dettes fournisseurs et des échéances reste à préciser avant son intégration.

# 13. DÉPENSES ET SALAIRES

## 13.1. Dépenses

Les dépenses doivent être enregistrées séparément des ventes.

Informations :
- Restaurant.
- Catégorie.
- Description.
- Montant.
- Date.
- Auteur.
- Justificatif éventuel.
- Statut de validation.

Catégories possibles :
- Eau.
- Électricité.
- Transport.
- Entretien.
- Matériel.
- Nettoyage.
- Petites dépenses.
- Autres.

## 13.2. Salaires

Le système doit permettre un suivi simple :
- Employé.
- Montant prévu.
- Montant payé.
- Solde restant.
- Date des paiements.
- Historique.

Les informations salariales doivent être accessibles uniquement aux utilisateurs autorisés.

Le module ne constitue pas un système complet de gestion des ressources humaines ou de paie réglementaire.

# 14. PERTES, OFFERTS, RÉCLAMATIONS

## 14.1. Pertes et offerts

Chaque déclaration doit pouvoir être enregistrée avec :
- Article concerné.
- Quantité.
- Type.
- Motif.
- Auteur du signalement.
- Validateur.
- Date.
- Statut.

Le signalement seul ne doit pas modifier le stock.

La sortie de stock intervient après validation officielle par un utilisateur autorisé.

## 14.2. Réclamations

Informations :
- Restaurant.
- Date et heure.
- Auteur du signalement.
- Serveur concerné, si applicable.
- Table ou commande concernée.
- Description.
- Type de réclamation.
- Solution apportée.
- Statut.

L'historique des traitements doit être conservé.

# 15. PROMOTIONS ET RÉSERVATIONS

## 15.1. Promotions

Les promotions doivent permettre :
- Un titre.
- Une description.
- Un produit ou plusieurs produits concernés.
- Un prix promotionnel ou un pourcentage de réduction.
- Une période de validité.
- Une image éventuelle.
- Un statut.

Les prix réellement appliqués aux commandes doivent rester conservés dans leur historique.

## 15.2. Réservations

Les réservations sont liées au site web du restaurant.

Informations :
- Restaurant.
- Nom du client.
- Téléphone.
- Date.
- Heure.
- Nombre de personnes.
- Statut.
- Commentaire éventuel.
- Historique des modifications.

Une réservation ne doit pas créer automatiquement une commande ou une facture.

# 16. JOURNAL D'AUDIT

Un journal d'audit doit conserver les opérations sensibles.

Il doit notamment enregistrer :
- L'établissement concerné.
- L'utilisateur responsable.
- L'action réalisée.
- Le type d'enregistrement concerné.
- L'identifiant de l'enregistrement.
- La date et l'heure.
- Les informations nécessaires pour comprendre le changement.
- Le motif lorsque requis.

Les actions suivantes doivent notamment être journalisées :
- Connexion et tentatives sensibles.
- Modification des permissions.
- Annulation de commande.
- Correction de facture.
- Validation ou correction de paiement.
- Modification du stock.
- Validation d'achat.
- Modification des paramètres.
- Actions de l'administration centrale.

Le journal ne doit pas être modifiable librement par les utilisateurs ordinaires.

Les mots de passe, jetons secrets et données d'authentification ne doivent jamais apparaître dans les journaux.

# 17. SYNCHRONISATION LOCAL-CLOUD

L'architecture prévoit un fonctionnement local et une synchronisation avec le cloud.

La base de données doit donc prendre en charge les besoins suivants :

- Création locale des opérations.
- Conservation des opérations en attente de synchronisation.
- Identification des opérations déjà synchronisées.
- Détection des doublons.
- Gestion des erreurs de synchronisation.
- Reprise après interruption Internet.
- Traçabilité des synchronisations.

## 17.1. Identifiants et synchronisation

Les identifiants doivent être compatibles avec la création d'enregistrements hors connexion.

Chaque opération synchronisable doit disposer d'une identité stable.

Le système doit utiliser des mécanismes d'idempotence pour éviter qu'une même commande, un même paiement ou un même mouvement de stock soit appliqué deux fois.

## 17.2. Gestion des conflits

Les conflits de synchronisation doivent être traités selon des règles définies par type de donnée.

Il ne faut pas appliquer une règle générale consistant à conserver systématiquement la dernière modification.

Exemples :
- Un paiement validé ne doit pas être remplacé silencieusement.
- Une commande ne doit pas être dupliquée.
- Un mouvement de stock ne doit pas être appliqué deux fois.
- Une modification de configuration doit être contrôlée.

Les opérations financières et les mouvements de stock nécessitent une gestion particulièrement stricte.

## 17.3. Fonctionnement sans Internet

Les opérations essentielles du restaurant doivent continuer à fonctionner sur le réseau local lorsque Internet est indisponible, sous réserve que le serveur local, le réseau et l'alimentation électrique fonctionnent.

La synchronisation cloud reprendra lorsque la connexion sera rétablie.

# 18. SUPPRESSION ET ARCHIVAGE

Les données importantes ne doivent pas être supprimées définitivement dans le cadre des opérations ordinaires.

La structure doit prévoir :
- L'archivage des produits.
- La désactivation des employés.
- L'archivage des fournisseurs.
- La conservation des anciennes commandes.
- La conservation des factures et paiements.
- La conservation des historiques.

Les suppressions définitives doivent être réservées à des procédures administratives contrôlées, conformes aux obligations légales et aux règles de conservation applicables.

# 19. SÉCURITÉ DE LA BASE DE DONNÉES

Les règles suivantes sont obligatoires :

- Contrôle d'accès côté serveur.
- Séparation stricte des données des établissements.
- Protection contre les injections SQL.
- Validation des données reçues.
- Gestion sécurisée des sessions.
- Protection des informations sensibles.
- Chiffrement des communications.
- Gestion sécurisée des secrets et identifiants techniques.
- Sauvegardes protégées.
- Journalisation des opérations sensibles.
- Limitation des accès à la base de données.

Aucun utilisateur ne doit pouvoir modifier directement les données auxquelles il n'a pas accès par ses permissions.

L'administration centrale ne doit pas bénéficier d'un accès illimité et permanent aux données opérationnelles des restaurants.

Tout accès exceptionnel doit être autorisé, limité et journalisé.

# 20. SAUVEGARDES ET RESTAURATION

La solution doit prévoir :

- Des sauvegardes locales.
- Des sauvegardes externes sécurisées.
- Une fréquence de sauvegarde définie.
- Une protection contre l'accès non autorisé.
- Une vérification de l'intégrité des sauvegardes.
- Des tests réguliers de restauration.

Une sauvegarde qui n'a jamais été testée ne doit pas être considérée comme une garantie suffisante.

La procédure de restauration doit être documentée.

# 21. ÉVOLUTIVITÉ

La base de données doit pouvoir accueillir progressivement de nouveaux modules.

Exemples :
- Gestion avancée des fournisseurs.
- Comptabilité plus complète.
- Ressources humaines.
- Fidélisation.
- Commandes externes.
- Analyses avancées.
- Intégrations de paiement.
- Gestion multi-établissements avancée.

L'ajout d'un module ne doit pas imposer la reconstruction des tables fondamentales ni la perte des données existantes.

Les modifications de structure doivent passer par des migrations versionnées, testées et réversibles lorsque cela est techniquement possible.

# 22. RÈGLES DE CONCEPTION À RESPECTER

1. Ne pas mélanger les données de plusieurs restaurants.
2. Ne pas stocker les mots de passe en clair.
3. Ne pas supprimer silencieusement les opérations financières.
4. Ne pas modifier les anciennes commandes à la suite d'un changement de prix.
5. Ne pas considérer une déclaration de paiement comme un paiement vérifié.
6. Ne pas modifier le stock sans mouvement traçable.
7. Ne pas déduire deux fois un même mouvement de stock.
8. Ne pas supprimer les données lorsqu'un module est désactivé.
9. Ne pas permettre à un utilisateur de dépasser ses permissions.
10. Ne pas créer de dépendance inutile entre les modules.
11. Ne pas appliquer une synchronisation aveugle qui écrase des données.
12. Ne pas effectuer de modification de schéma directement en production sans migration et validation.

# 23. CHOIX TECHNIQUES EN ATTENTE DE VALIDATION

Ce document définit la structure logique et les règles métier de la base de données.

Les décisions suivantes restent à valider dans la conception technique :

- Système de gestion de base de données.
- Organisation exacte de la base locale et de la base cloud.
- Stratégie de synchronisation.
- Structure physique des tables.
- Index et contraintes.
- Gestion des migrations.
- Stratégie de sauvegarde.
- Outils de surveillance et de restauration.

Aucun choix ne doit être considéré comme définitif simplement parce qu'un outil est déjà connecté au projet.

L'utilisation éventuelle de Supabase doit être évaluée au regard de l'architecture local-first.

# 24. INSTRUCTIONS POUR CLAUDE

Claude doit respecter les règles suivantes :

1. Lire ce document avant toute conception ou modification de la base de données.
2. Respecter les règles métier déjà validées dans les autres documents.
3. Ne pas inventer de nouvelles règles métier.
4. Ne pas créer de tables ou de colonnes sans cohérence avec les documents de référence.
5. Ne pas modifier une structure déjà validée sans expliquer les raisons et demander une autorisation.
6. Prévoir des migrations versionnées.
7. Préserver les données existantes.
8. Prévoir les contrôles de sécurité côté serveur.
9. Tester les opérations sensibles.
10. Signaler les ambiguïtés avant de prendre une décision métier.
11. Ne jamais exposer les secrets ou les données sensibles.
12. Ne jamais effectuer de modification destructive sans autorisation explicite.

Avant toute création réelle de la base de données, Claude doit présenter :
- Le modèle relationnel proposé.
- Les tables et leurs relations.
- Les contraintes d'intégrité.
- Les règles de sécurité.
- La stratégie de synchronisation.
- Les migrations prévues.

La création réelle de la base de données devra attendre la validation de l'architecture technique et de ce modèle.

---

**Fin du document DATABASE.md**