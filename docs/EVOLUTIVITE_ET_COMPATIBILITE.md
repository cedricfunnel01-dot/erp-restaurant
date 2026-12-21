# EVOLUTIVITE_ET_COMPATIBILITE.md
# ÉVOLUTIVITÉ ET COMPATIBILITÉ — ERP RESTAURATION

## 1. Objectif

Ce document définit les principes permettant de faire évoluer l'ERP RESTAURATION sans compromettre son fonctionnement, sa sécurité, ses données ou les installations déjà déployées.

L'ERP doit pouvoir accompagner plusieurs établissements ayant des organisations et des besoins différents, tout en conservant un noyau logiciel commun.

Les objectifs sont de :
- Permettre l'ajout progressif de fonctionnalités.
- Éviter de développer une version différente pour chaque restaurant.
- Préserver les données existantes.
- Maintenir la compatibilité entre les versions.
- Permettre l'évolution des abonnements et des modules.
- Faciliter la maintenance et les mises à jour.
- Préparer l'arrivée de nouveaux types d'établissements.
- Limiter les risques de régression.

## 2. Principes fondamentaux

Les règles suivantes sont obligatoires :

- Un seul produit ERP avec un noyau commun.
- Une architecture modulaire.
- Des fonctionnalités activables selon les droits et les abonnements.
- Des configurations propres à chaque établissement.
- Une séparation stricte des données entre restaurants.
- Aucune personnalisation client ne doit nécessiter une copie indépendante du logiciel.
- Les nouvelles fonctionnalités ne doivent pas fragiliser les fonctionnalités validées.
- Les évolutions de la base de données doivent préserver les données existantes.
- Les changements importants doivent être testés avant déploiement.
- Les anciennes versions doivent disposer d'une stratégie de migration ou de retrait maîtrisée.

## 3. Noyau commun de l'ERP

Le noyau commun contient les mécanismes indispensables à tous les établissements.

Il comprend notamment :
- Authentification.
- Gestion des établissements.
- Utilisateurs.
- Rôles et permissions.
- Isolation des données.
- Gestion des sessions.
- Journalisation.
- Paramètres généraux.
- Sécurité.
- Gestion des versions.
- Sauvegardes.

Ces mécanismes ne doivent pas être dupliqués pour chaque restaurant.

Les modules métier doivent utiliser les mêmes fondations.

## 4. Architecture modulaire

Chaque grand domaine fonctionnel doit être organisé de manière à limiter les dépendances inutiles.

Exemples de modules :
- Tables et sessions.
- Menu.
- Commandes.
- Production.
- Caisse.
- Facturation.
- Stocks.
- Achats.
- Dépenses.
- Rapports.
- QR client.
- Administration centrale.

Chaque module doit avoir :
- Un périmètre fonctionnel clair.
- Des règles métier documentées.
- Des permissions définies.
- Des données identifiées.
- Des interfaces avec les autres modules.
- Des tests adaptés.

Un module ne doit pas modifier directement les données internes d'un autre module sans passer par les mécanismes prévus.

## 5. Activation et désactivation des modules

Les fonctionnalités peuvent être activées ou désactivées selon :
- Le plan d'abonnement.
- Les autorisations commerciales.
- Les besoins de l'établissement.
- Les dépendances techniques entre modules.

L'activation d'un module ne doit pas nécessiter de modifier le code source propre à un restaurant.

Règles :
- Les modules autorisés doivent être configurables depuis l'administration prévue.
- Un module désactivé ne doit pas être accessible aux utilisateurs.
- Les API doivent également vérifier son activation.
- Les données historiques d'un module désactivé doivent être conservées.
- Désactiver un module ne doit pas supprimer ses données.
- Les dépendances obligatoires entre modules doivent être vérifiées.
- Un changement d'abonnement ne doit pas entraîner de perte de données.

Les modules fondamentaux nécessaires à la sécurité et au fonctionnement du système ne peuvent pas être désactivés commercialement.

## 6. Configuration par établissement

Chaque restaurant doit pouvoir adapter l'ERP à son organisation sans modifier le noyau logiciel.

Les paramètres configurables peuvent comprendre :
- Nom et informations du restaurant.
- Logo.
- Zones et tables.
- Catégories du menu.
- Pôles de production.
- Articles et prix.
- Périodes de disponibilité.
- Moyens de paiement.
- Utilisateurs et permissions.
- Paramètres d'impression.
- Modules activés.

Les configurations doivent être stockées dans les données de l'établissement.

Elles ne doivent pas être codées en dur dans l'application.

## 7. Personnalisation maîtrisée

Les besoins particuliers des clients doivent être pris en compte.

Avant toute adaptation, il faut déterminer si le besoin peut être satisfait par :
1. Un paramètre existant.
2. Une permission.
3. Un module configurable.
4. Une amélioration commune du produit.
5. Une fonctionnalité spécifique à étudier.

Une demande particulière ne doit pas automatiquement conduire à créer une version différente du logiciel.

Lorsqu'une amélioration peut bénéficier à plusieurs restaurants, elle doit être étudiée pour le noyau commun.

Toute personnalisation doit respecter les règles de sécurité, de maintenance et de compatibilité.

## 8. Gestion des versions

Chaque version doit être identifiable.

Le système doit permettre de connaître :
- La version de l'application.
- La version du schéma de base de données.
- La date de déploiement.
- Les changements apportés.
- Les corrections incluses.
- Les éventuelles incompatibilités.
- Les établissements concernés.

Les changements importants doivent être accompagnés de notes de version.

Une version ne doit pas être déployée sans validation préalable.

## 9. Compatibilité des données

La structure de la base de données doit évoluer progressivement.

Règles :
- Ne jamais supprimer une colonne ou une table utilisée sans analyse préalable.
- Ne jamais supprimer l'historique commercial pour simplifier une migration.
- Prévoir des migrations versionnées.
- Tester les migrations sur une copie des données.
- Prévoir une sauvegarde avant toute migration importante.
- Préserver les relations entre les données.
- Vérifier l'intégrité après migration.
- Prévoir une stratégie de retour arrière ou de restauration adaptée.

Les modifications destructives doivent faire l'objet d'une procédure particulière et d'une validation explicite.

## 10. Compatibilité des API et interfaces

Les API internes et les interfaces doivent évoluer sans casser inutilement les fonctionnalités existantes.

Règles :
- Identifier les changements incompatibles.
- Documenter les modifications.
- Éviter de supprimer brutalement des champs utilisés.
- Prévoir une période de transition lorsque nécessaire.
- Versionner les API publiques ou externes lorsque cela est pertinent.
- Tester les interfaces qui dépendent des API modifiées.

Les anciennes versions d'appareils ou de clients ne doivent pas être considérées comme compatibles sans vérification.

## 11. Compatibilité du fonctionnement local-first

L'évolution du produit doit préserver son fonctionnement local.

Règles :
- Les fonctions essentielles du restaurant doivent rester disponibles sans Internet.
- Les changements cloud ne doivent pas bloquer les opérations locales essentielles.
- Les mises à jour doivent être compatibles avec les installations locales.
- Les synchronisations doivent gérer les versions et les conflits.
- Les données locales doivent rester protégées pendant les mises à jour.
- Les interruptions de synchronisation ne doivent pas provoquer de doublons ou de pertes.

Toute évolution de l'architecture locale ou cloud doit être testée dans des conditions proches de celles d'un restaurant.

## 12. Compatibilité matérielle

L'ERP doit pouvoir fonctionner sur plusieurs configurations matérielles validées.

Les équipements concernés comprennent :
- Ordinateur classique.
- Mini-PC.
- Imprimantes thermiques.
- Routeurs.
- Onduleurs.
- Tablettes.
- Téléphones.

Les configurations minimales et recommandées seront définies à partir des tests.

Une nouvelle version ne doit pas augmenter fortement les besoins matériels sans évaluation et communication préalable.

Les équipements officiellement supportés doivent être documentés.

## 13. Compatibilité des établissements

Le même ERP doit pouvoir être configuré pour :
- Restaurant traditionnel.
- Restaurant moderne.
- Maquis.
- Bar-restaurant.
- Établissement combinant plusieurs pôles de production.

Les différences d'organisation doivent être gérées par les modules, les paramètres et les permissions.

Exemple :
Un établissement peut avoir une cuisine traditionnelle, une cuisine moderne et un bar, tandis qu'un autre peut n'avoir qu'une cuisine et un comptoir.

Le système ne doit pas imposer des postes inutiles.

## 14. Multi-établissements

Le produit doit permettre à un propriétaire autorisé de gérer plusieurs restaurants.

Règles :
- Chaque établissement conserve ses propres données.
- Les utilisateurs ont des droits limités à leur périmètre.
- Les rapports multi-établissements sont accessibles uniquement aux personnes autorisées.
- Les stocks, commandes, caisses et factures restent séparés.
- Les configurations peuvent varier d'un établissement à l'autre.
- Une mise à jour doit préserver les données de tous les établissements.

Une modification dans un restaurant ne doit pas modifier automatiquement la configuration d'un autre.

## 15. Évolutions de l'abonnement

Le système doit permettre de faire évoluer les plans commerciaux.

Les plans envisagés sont :
- Essentiel.
- Professionnel.
- Premium.

Les droits et modules associés seront définis dans la configuration commerciale.

Règles :
- Un changement de plan ne doit pas supprimer les données.
- Une fonctionnalité désactivée ne doit plus être accessible selon les conditions du changement.
- Les données historiques doivent rester conservées.
- Le retour vers un plan supérieur doit permettre de retrouver les fonctions autorisées.
- Les conséquences d'un changement de plan doivent être expliquées au client avant application.

Les règles de facturation des abonnements seront définies dans le volet commercial.

## 16. Tests de compatibilité et de non-régression

Toute évolution doit être testée.

Les vérifications comprennent :
- Fonctionnement des modules existants.
- Compatibilité des données.
- Migrations de base de données.
- Permissions.
- Isolation des établissements.
- Interfaces.
- API.
- Synchronisation.
- Impression.
- Fonctionnement hors Internet.
- Compatibilité matérielle.

Les tests définis dans `TEST_PLAN.md` s'appliquent à toutes les évolutions concernées.

## 17. Déploiement des mises à jour

Les mises à jour doivent être progressives et contrôlées.

Avant un déploiement :
- Vérifier les changements.
- Exécuter les tests.
- Vérifier les dépendances.
- Sauvegarder les données.
- Tester la migration.
- Préparer la procédure de retour arrière.
- Définir les établissements concernés.
- Prévoir une communication adaptée.

Après le déploiement :
- Vérifier le fonctionnement.
- Vérifier les journaux.
- Contrôler les erreurs.
- Vérifier la synchronisation.
- Confirmer l'intégrité des données.

Une mise à jour problématique doit pouvoir être interrompue ou faire l'objet d'une procédure de restauration.

## 18. Gestion des demandes d'évolution des clients

Notre entreprise souhaite accompagner les restaurants dans la durée.

Les demandes des clients doivent être recueillies et étudiées.

Chaque demande doit être documentée avec :
- Établissement concerné.
- Besoin exprimé.
- Problème rencontré.
- Fréquence du besoin.
- Utilisateurs concernés.
- Impact opérationnel.
- Priorité.
- Coût estimé.
- Risques éventuels.
- Décision prise.

Les demandes peuvent être classées en :
- Correction d'un problème.
- Configuration existante.
- Amélioration commune.
- Nouveau module.
- Fonctionnalité spécifique à étudier.

L'écoute du client ne signifie pas que toutes les demandes doivent être développées immédiatement.

Les évolutions doivent rester cohérentes avec la vision globale du produit.

## 19. Préparation des évolutions futures

L'architecture doit permettre d'envisager progressivement :
- Intégrations Mobile Money.
- Comptabilité avancée.
- Gestion RH.
- Fidélisation.
- Réservations.
- Commandes externes.
- Analyses avancées.
- Automatisations.
- Gestion multi-établissements enrichie.
- Nouveaux équipements et périphériques.

Ces possibilités doivent être anticipées raisonnablement sans développer prématurément des fonctionnalités non nécessaires au MVP.

## 20. Règles obligatoires pour le développeur

Le développeur doit :
- Lire ce document avant toute évolution importante.
- Préserver le noyau commun.
- Éviter les duplications de code.
- Ne pas créer de version indépendante pour un client sans décision explicite.
- Préserver les données historiques.
- Utiliser des migrations versionnées.
- Tester les changements.
- Documenter les incompatibilités.
- Signaler les risques.
- Ne pas modifier l'architecture sans autorisation.
- Vérifier les impacts sur les établissements existants.

Une demande client ne doit jamais justifier une modification risquée non validée.

## 21. Principe final

L'ERP RESTAURATION doit grandir avec les restaurants.

Il doit pouvoir accueillir de nouveaux établissements, de nouveaux besoins et de nouvelles fonctionnalités sans perdre sa cohérence.

Nous construisons un produit commun, configurable et évolutif, qui doit rester fiable et maintenable dans le temps.

Notre objectif n'est pas de reconstruire l'ERP à chaque nouveau client, mais de faire évoluer intelligemment le même produit au bénéfice de tous les établissements.