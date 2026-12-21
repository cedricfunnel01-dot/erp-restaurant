# TEST_PLAN.md
# PLAN DE TESTS ET DE VALIDATION — ERP RESTAURATION

## 1. Objectif

Ce document définit la stratégie de tests applicable au développement, à la validation et à la mise en production de l'ERP RESTAURATION.

Les objectifs sont de :
- Vérifier le bon fonctionnement de chaque fonctionnalité.
- Détecter les erreurs avant leur utilisation en restaurant.
- Protéger les données commerciales et financières.
- Vérifier les droits et permissions des utilisateurs.
- Garantir la séparation des données entre établissements.
- Vérifier le fonctionnement en réseau local sans Internet.
- Éviter les régressions lors des évolutions.
- Contrôler la stabilité du système avant son installation chez un client.

Aucune fonctionnalité ne doit être considérée comme terminée uniquement parce que son interface semble fonctionner.

## 2. Principes généraux

Les règles suivantes sont obligatoires :

- Chaque fonctionnalité développée doit être testée.
- Les tests doivent être adaptés aux risques de la fonctionnalité.
- Les résultats des tests doivent être vérifiables.
- Les erreurs détectées doivent être corrigées avant validation.
- Les fonctionnalités déjà validées doivent être protégées par des tests de non-régression.
- Les tests doivent être réalisés dans un environnement distinct de la production.
- Les données réelles des restaurants ne doivent pas être utilisées sans autorisation et protections adaptées.
- Les tests doivent couvrir les cas normaux, les erreurs et les utilisations inhabituelles.
- Une modification importante ne doit pas être considérée comme validée sans vérification de ses effets sur les autres modules.

La priorité est donnée à la fiabilité des opérations commerciales et à la sécurité des données.

## 3. Types de tests

### 3.1 Tests unitaires

Ils vérifient le fonctionnement d'une petite partie du code indépendamment du reste du système.

Exemples :
- Calcul du total d'une addition.
- Calcul du solde restant.
- Vérification d'une permission.
- Calcul d'une quantité de stock.
- Validation d'un montant.
- Vérification d'un état de commande.

### 3.2 Tests d'intégration

Ils vérifient que plusieurs composants fonctionnent correctement ensemble.

Exemples :
- Commande QR vers caisse.
- Caisse vers production.
- Paiement vers addition.
- Achat validé vers stock.
- Création d'un compte vers attribution des permissions.
- Synchronisation locale vers cloud.

### 3.3 Tests fonctionnels

Ils vérifient que l'utilisateur peut accomplir correctement une tâche prévue.

Exemples :
- Un serveur ouvre une table et prend une commande.
- Un caissier valide un paiement.
- Un responsable de cuisine marque un article comme prêt.
- Un gérant enregistre une dépense.

### 3.4 Tests de sécurité

Ils vérifient que les accès et les données sont correctement protégés.

Exemples :
- Un serveur ne peut pas accéder aux rapports financiers réservés.
- Un utilisateur ne peut pas consulter un autre établissement.
- Un client QR ne peut pas accéder à l'administration.
- Un employé suspendu ne peut plus ouvrir une nouvelle session.

### 3.5 Tests de performance

Ils vérifient que le système reste suffisamment rapide dans des conditions d'utilisation réalistes.

Exemples :
- Plusieurs commandes envoyées simultanément.
- Plusieurs employés connectés.
- Affichage du tableau de bord pendant un service.
- Consultation d'un historique de commandes.

Les objectifs chiffrés de performance seront définis avant la mise en production.

### 3.6 Tests de compatibilité

Ils vérifient le fonctionnement sur les équipements et navigateurs retenus.

Exemples :
- Ordinateur Windows.
- Tablette.
- Téléphone Android.
- Navigateurs pris en charge.
- Imprimantes compatibles.

### 3.7 Tests de résilience

Ils vérifient le comportement du système lorsqu'un problème survient.

Exemples :
- Coupure Internet.
- Redémarrage du serveur local.
- Coupure électrique.
- Déconnexion d'un appareil.
- Échec de synchronisation.
- Interruption pendant une opération.

## 4. Environnements de test

Trois environnements doivent être distingués.

### 4.1 Environnement de développement

Utilisé par les développeurs pour construire et vérifier les fonctionnalités.

Il peut contenir des données fictives.

### 4.2 Environnement de préproduction

Il reproduit autant que possible les conditions de fonctionnement d'un restaurant.

Il permet de vérifier une version complète avant son installation chez un client.

### 4.3 Environnement de production

Il correspond à l'installation réellement utilisée par le restaurant.

Les tests destructifs et les expérimentations ne doivent jamais être réalisés directement sur les données commerciales de production.

## 5. Organisation des tests par module

### 5.1 Authentification et utilisateurs

Vérifier :
- Création d'un compte.
- Connexion.
- Déconnexion.
- Mot de passe incorrect.
- Réinitialisation du mot de passe.
- Suspension d'un compte.
- Révocation d'une session.
- Protection contre les tentatives répétées.
- Accès multifacteur pour les comptes concernés.

Résultat attendu : seuls les utilisateurs autorisés peuvent accéder au système.

### 5.2 Rôles et permissions

Vérifier :
- Chaque rôle dispose des permissions prévues.
- Un employé ne peut pas modifier ses propres permissions.
- Un gérant respecte les limites fixées par le patron.
- Les actions sensibles sont protégées.
- Les modifications de permissions sont journalisées.
- Les contrôles sont effectués côté serveur.

Résultat attendu : aucune opération non autorisée ne peut être exécutée.

### 5.3 Établissements et isolation des données

Vérifier :
- Création de plusieurs établissements de test.
- Séparation des utilisateurs.
- Séparation des commandes.
- Séparation des stocks.
- Séparation des factures.
- Séparation des rapports.
- Tentatives d'accès croisé par modification d'identifiants.
- Accès multi-établissements uniquement lorsqu'il est autorisé.

Résultat attendu : aucune fuite de données entre restaurants.

### 5.4 Tables et sessions

Vérifier :
- Création des tables.
- Affectation des zones.
- Ouverture d'une session.
- Occupation et libération d'une table.
- Déplacement d'une table.
- Fusion de tables.
- Division d'une addition.
- Une seule session active par table selon les règles prévues.
- Blocage des anciennes sessions QR après clôture.
- Clôture uniquement lorsque les conditions sont remplies.

Résultat attendu : les tables, sessions et additions restent cohérentes.

### 5.5 Menu et disponibilités

Vérifier :
- Création d'un article.
- Modification du prix.
- Classement par catégorie.
- Affectation à un pôle.
- Activation et désactivation.
- Disponibilité selon les périodes.
- Affichage des articles indisponibles.
- Blocage de l'envoi d'un panier contenant un article devenu indisponible.
- Conservation du panier en cas de blocage.

Résultat attendu : le client et les employés voient les disponibilités réelles.

### 5.6 Commandes

Vérifier :
- Commande par QR.
- Commande par serveur.
- Commande enregistrée par la caisse.
- Ajout d'articles à une session existante.
- Plusieurs commandes pour une même table.
- Attribution du serveur responsable.
- Identification de l'origine de chaque commande.
- Protection contre les doubles envois.
- Conservation des commandes après fermeture du téléphone client.
- Modification et annulation selon les permissions.

Résultat attendu : les commandes sont centralisées, traçables et ne sont pas dupliquées.

### 5.7 Production

Vérifier :
- Routage vers le bon pôle.
- Réception d'une commande.
- Acceptation.
- Passage en préparation.
- Passage à l'état prêt.
- Récupération par le serveur.
- Distinction entre prêt et servi.
- Affichage des commandes en cours.
- Impression des bons si cette fonction est activée.

Résultat attendu : chaque poste reçoit les bons articles et les états restent cohérents.

### 5.8 Caisse, additions et facturation

Vérifier :
- Réception automatique des commandes.
- Calcul du total.
- Ajout de commandes.
- Paiement en espèces.
- Paiement par Wave.
- Paiement par Orange Money.
- Paiement par MTN Mobile Money.
- Paiement par Moov Money.
- Paiement par carte lorsque disponible.
- Paiements partiels.
- Paiements combinés.
- Paiements en attente de vérification.
- Confirmation de paiement.
- Impression de facture.
- Correction et annulation avec motif.
- Conservation de l'historique.
- Clôture après règlement complet et validation.

Scénario obligatoire : addition de 45 000 FCFA réglée par deux paiements, 35 000 FCFA par Wave et 10 000 FCFA par un autre moyen.

Résultat attendu : le total, les paiements et le solde sont exacts, sans double comptabilisation.

### 5.9 Stocks et achats

Vérifier :
- Création d'un article de stock.
- Enregistrement d'un achat.
- Réception d'un achat.
- Validation de la réception.
- Augmentation du stock après validation.
- Déduction des ventes selon les règles définies.
- Pertes.
- Offerts.
- Casse.
- Repas du personnel.
- Inventaire.
- Correction justifiée d'un écart.
- Historique des mouvements.
- Séparation des responsabilités par pôle.

Résultat attendu : les mouvements sont exacts et traçables, sans double déduction.

### 5.10 Dépenses et salaires

Vérifier :
- Création d'une dépense.
- Catégorie.
- Montant.
- Date.
- Justificatif facultatif.
- Statut en attente.
- Validation.
- Historique.
- Enregistrement d'un salaire.
- Paiement partiel.
- Calcul du solde restant.
- Protection des informations sensibles.

Résultat attendu : les données financières sont exactes et accessibles uniquement aux personnes autorisées.

### 5.11 Rapports

Vérifier :
- Chiffre d'affaires.
- Ventes par période.
- Ventes par produit.
- Ventes par pôle.
- Encaissements.
- Paiements en attente.
- Dépenses.
- Achats.
- Stocks.
- Pertes.
- Salaires selon permissions.
- Export PDF.
- Export Excel.

Vérifier particulièrement que le chiffre d'affaires n'est pas confondu avec les encaissements réellement confirmés.

### 5.12 Administration centrale

Vérifier :
- Création d'un établissement.
- Suspension.
- Archivage.
- Activation d'un abonnement.
- Échéance.
- Activation des modules.
- Gestion des versions.
- Support technique.
- Journalisation des interventions.
- Limitation des accès aux données des restaurants.

Résultat attendu : l'administration centrale ne permet pas de contourner les protections des établissements.

## 6. Tests du fonctionnement local-first

Ces tests sont obligatoires avant le déploiement.

### Scénario A : fonctionnement normal

1. Le restaurant démarre son serveur local.
2. Les employés se connectent.
3. Les commandes sont enregistrées.
4. La caisse et les postes de production communiquent.
5. Les données sont conservées.

Résultat attendu : le système fonctionne normalement sur le réseau local.

### Scénario B : coupure Internet

1. Le système fonctionne normalement.
2. La connexion Internet est interrompue.
3. Les clients et employés utilisent le réseau local.
4. Les commandes et paiements sont enregistrés localement.
5. Internet revient.
6. La synchronisation reprend.

Résultat attendu : les fonctions locales essentielles restent disponibles et les données sont synchronisées sans doublons ni perte.

### Scénario C : redémarrage du serveur

1. Des données de test sont enregistrées.
2. Le serveur local est redémarré.
3. Les employés se reconnectent.
4. Les données sont vérifiées.

Résultat attendu : les données validées restent disponibles après redémarrage.

### Scénario D : interruption électrique

1. Le système est en fonctionnement.
2. L'alimentation électrique est interrompue.
3. Le matériel est redémarré.
4. Les données sont contrôlées.
5. La procédure de reprise est exécutée.

Résultat attendu : les données validées sont préservées ou récupérables selon les garanties définies.

## 7. Tests de sécurité prioritaires

Les tests suivants sont obligatoires avant toute mise en production :

- Tentative d'accès avec un compte suspendu.
- Tentative d'élévation de privilèges.
- Tentative d'accès aux données d'un autre établissement.
- Modification d'un prix depuis le navigateur.
- Modification d'un montant de paiement.
- Double envoi d'une commande.
- Réutilisation d'une ancienne session QR.
- Tentative d'accès aux API sans autorisation.
- Injection de données malveillantes.
- Accès aux journaux et sauvegardes.
- Vérification des secrets absents du dépôt de code.
- Vérification des permissions sur les opérations sensibles.

Toute faille critique ou élevée doit être corrigée avant le déploiement concerné.

Les tests d'intrusion doivent être réalisés uniquement sur des systèmes et environnements autorisés.

## 8. Tests de performance

Le système doit être testé dans des conditions proches de l'utilisation réelle.

Les scénarios doivent couvrir :
- Plusieurs employés connectés.
- Plusieurs commandes simultanées.
- Plusieurs tables actives.
- Consultation des rapports.
- Impression de plusieurs bons.
- Synchronisation après une interruption Internet.

Les objectifs chiffrés de temps de réponse, de charge et de nombre d'utilisateurs simultanés seront définis après les premiers essais techniques et avant le pilote.

Les tests doivent tenir compte des capacités du matériel utilisé chez le client.

## 9. Tests de compatibilité

Vérifier les équipements retenus :
- Ordinateur de caisse.
- Ordinateur ou mini-PC serveur.
- Tablettes professionnelles.
- Téléphones Android.
- Navigateurs pris en charge.
- Imprimantes thermiques.
- Réseau Wi-Fi local.

Les appareils et versions officiellement supportés doivent être documentés.

## 10. Tests de non-régression

Après chaque modification importante, vérifier que les fonctionnalités déjà validées continuent de fonctionner.

Exemples :
- Une modification des commandes ne doit pas casser la caisse.
- Une modification des paiements ne doit pas fausser les rapports.
- Une modification des stocks ne doit pas provoquer de double déduction.
- Une modification des permissions ne doit pas ouvrir des accès interdits.
- Une modification de la synchronisation ne doit pas dupliquer les commandes.
- Une modification du menu ne doit pas casser le parcours QR.

Les tests automatisés existants doivent être exécutés régulièrement et intégrés au processus de validation du code.

## 11. Gestion des anomalies

Chaque anomalie doit être documentée.

Informations à conserver :
- Identifiant de l'anomalie.
- Date de détection.
- Module concerné.
- Description.
- Étapes pour reproduire.
- Résultat attendu.
- Résultat obtenu.
- Niveau de gravité.
- Version concernée.
- Correctif appliqué.
- Résultat du nouveau test.

Niveaux de gravité :

- Critique : perte de données, faille grave, paiement incorrect ou système inutilisable.
- Élevé : fonction importante indisponible ou résultat commercial incorrect.
- Moyen : fonctionnalité secondaire perturbée.
- Faible : défaut visuel ou gêne limitée.

Une anomalie critique ou élevée bloque la validation de la fonctionnalité ou du déploiement concerné.

## 12. Processus de validation d'une fonctionnalité

Chaque fonctionnalité doit suivre le processus suivant :

1. Lire les documents de référence.
2. Définir les critères d'acceptation.
3. Identifier les risques.
4. Développer la fonctionnalité.
5. Exécuter les tests unitaires.
6. Exécuter les tests d'intégration.
7. Exécuter les tests fonctionnels.
8. Exécuter les tests de sécurité applicables.
9. Vérifier les régressions.
10. Corriger les anomalies.
11. Présenter les résultats.
12. Attendre la validation avant de considérer la fonctionnalité comme terminée.

Le développeur ne doit pas déclarer une fonctionnalité validée sans résultats vérifiables.

## 13. Validation avant installation chez un client

Avant une installation commerciale, vérifier :

- Tous les modules prévus pour le client sont testés.
- Les comptes et permissions sont vérifiés.
- L'isolation des données est testée.
- Les commandes et paiements sont testés.
- Les impressions fonctionnent.
- Les sauvegardes sont opérationnelles.
- La restauration a été testée.
- Le fonctionnement sans Internet est vérifié.
- Les équipements sont compatibles.
- Aucune anomalie critique ou élevée connue ne reste ouverte.
- Le personnel peut suivre les principales procédures.
- La procédure de support est prête.

Une installation commerciale ne doit pas être considérée comme prête tant que ces critères ne sont pas remplis.

## 14. Tests pendant le pilote

Le premier établissement pilote permettra de vérifier le système dans les conditions réelles d'un restaurant.

Pendant cette phase :
- Observer les opérations quotidiennes.
- Recueillir les retours des employés.
- Vérifier les temps de réponse.
- Contrôler les commandes et paiements.
- Comparer les résultats aux opérations réellement effectuées.
- Documenter les difficultés.
- Corriger les anomalies.
- Ne pas introduire de changements risqués pendant le service sans procédure adaptée.

Le pilote doit être encadré et ne doit pas exposer le restaurant à des risques commerciaux évitables.

## 15. Rapport de tests

Chaque version importante doit disposer d'un rapport indiquant :

- Version testée.
- Date.
- Environnement.
- Fonctionnalités concernées.
- Tests exécutés.
- Tests réussis.
- Tests échoués.
- Anomalies ouvertes.
- Risques connus.
- Décision de validation.

Les résultats doivent être conservés dans le projet.

## 16. Règles obligatoires pour le développeur

Le développeur doit :
- Lire ce document avant de réaliser une tâche.
- Définir les tests adaptés à chaque fonctionnalité.
- Ne pas supprimer un test pour faire passer une modification.
- Ne pas ignorer un test échoué.
- Ne pas masquer une anomalie.
- Signaler les tests impossibles à réaliser.
- Expliquer les résultats.
- Préserver les tests de non-régression.
- Attendre la validation du responsable du projet pour les fonctionnalités importantes.

Si une règle métier est ambiguë, le développeur doit demander une clarification au lieu d'inventer un comportement.

## 17. Évolutions futures

La stratégie de tests pourra évoluer avec le produit.

Améliorations possibles :
- Automatisation plus complète des tests.
- Tests de charge avancés.
- Tests de restauration automatisés.
- Intégration continue.
- Tests de sécurité spécialisés.
- Tests sur plusieurs configurations matérielles.
- Vérification automatisée des mises à jour.

Ces améliorations doivent être introduites progressivement, sans compliquer inutilement le MVP.

## 18. Principe final

Une fonctionnalité n'est pas terminée parce qu'elle a été codée.

Elle est terminée lorsqu'elle respecte les règles métier, fonctionne dans les conditions prévues, protège les données et a passé les tests nécessaires.

La fiabilité de l'ERP RESTAURATION est une responsabilité commune à toutes les étapes du projet.