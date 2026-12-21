# ARCHITECTURE — ARCHITECTURE TECHNIQUE DE L'ERP RESTAURATION

**Projet :** ERP Restauration  
**Version :** 1.0  
**Statut :** Document de conception technique — décisions technologiques à valider

---

# 1. OBJECTIF DU DOCUMENT

Ce document définit l'organisation technique générale de l'ERP Restauration.

Il explique comment les différentes parties du logiciel doivent communiquer, comment les données sont stockées, comment le système fonctionne localement et comment il évolue.

L'architecture doit répondre aux besoins suivants :

- Fonctionnement local dans un restaurant.
- Utilisation sur plusieurs appareils connectés au réseau local.
- Continuité des opérations principales sans Internet.
- Synchronisation avec une infrastructure distante lorsque la connexion revient.
- Gestion de plusieurs établissements indépendants.
- Sécurité des données.
- Évolutivité et maintenance.
- Déploiement sur un ordinateur classique ou un mini-PC.

Ce document définit les principes d'architecture. Le choix définitif des technologies et des outils doit être effectué après une étude technique et une validation explicite.

# 2. PRINCIPES ARCHITECTURAUX

L'architecture doit respecter les principes suivants :

1. Local-first : les opérations essentielles du restaurant ne doivent pas dépendre d'Internet.
2. Modularité : chaque domaine fonctionnel doit être organisé de manière cohérente.
3. Séparation des responsabilités : interface, logique métier et stockage des données doivent être distincts.
4. Sécurité par conception : les contrôles de sécurité doivent être intégrés dès le début.
5. Isolation des établissements : les données d'un restaurant ne doivent pas être accessibles à un autre.
6. Traçabilité : les opérations importantes doivent conserver leur historique.
7. Évolutivité : les nouvelles fonctionnalités doivent pouvoir être ajoutées sans dégrader les fonctionnalités existantes.
8. Maintenabilité : le code doit rester compréhensible et testable.
9. Résilience : les erreurs réseau ou les interruptions de service ne doivent pas entraîner une perte silencieuse de données.
10. Simplicité opérationnelle : l'installation, les mises à jour et la maintenance doivent être accessibles avec des moyens raisonnables.

# 3. ARCHITECTURE GÉNÉRALE : LOCAL-FIRST

## 3.1. Principe

Chaque restaurant doit disposer d'une installation locale de l'ERP.

Cette installation peut fonctionner sur :

- Un ordinateur classique.
- Un mini-PC dédié.

L'appareil local héberge les services nécessaires au fonctionnement du restaurant.

Les autres appareils autorisés accèdent à l'application par le réseau local.

Le cloud intervient en complément pour les fonctionnalités qui nécessitent une infrastructure distante.

## 3.2. Architecture logique

L'architecture générale comprend les éléments suivants :

1. Les appareils utilisateurs.
2. Le réseau local du restaurant.
3. Le serveur local ERP.
4. La base de données locale.
5. Les services de synchronisation.
6. L'infrastructure cloud centrale.
7. L'interface d'administration du fournisseur.

Schéma conceptuel :

```text
                 APPAREILS UTILISATEURS
       ┌───────────┬───────────┬────────────┐
       │  Caisse   │ Serveurs  │ Production │
       │           │           │  Cuisine   │
       └───────────┴───────────┴────────────┘
                       │
                       │ Réseau local
                       ▼
             ┌──────────────────────┐
             │    SERVEUR LOCAL     │
             │                      │
             │  Application ERP     │
             │  API locale          │
             │  Logique métier      │
             │  Gestion des accès   │
             │  Synchronisation     │
             └──────────────────────┘
                       │
                       ▼
             ┌──────────────────────┐
             │ BASE DE DONNÉES      │
             │ LOCALE               │
             └──────────────────────┘
                       │
                       │ Internet disponible
                       ▼
             ┌──────────────────────┐
             │ INFRASTRUCTURE CLOUD │
             │                      │
             │ Sauvegardes          │
             │ Synchronisation      │
             │ Administration       │
             │ Services distants    │
             └──────────────────────┘
```

Ce schéma représente les responsabilités générales. Les technologies et les protocoles de communication seront définis après étude.

## 3.3. Indépendance du réseau Internet

Le fonctionnement quotidien ne doit pas dépendre d'une connexion permanente au cloud.

Lorsque Internet est indisponible, le restaurant doit pouvoir continuer à utiliser localement :

- La caisse.
- Les commandes.
- La gestion des tables.
- Le suivi de production.
- La facturation.
- Les paiements enregistrés manuellement.
- Les stocks.
- Les rapports locaux.
- La gestion des utilisateurs selon les droits déjà disponibles.

Les opérations réalisées localement doivent être conservées et synchronisées ultérieurement.

Cette continuité suppose que le serveur local, le réseau local et l'alimentation électrique restent opérationnels.

# 4. SERVEUR LOCAL

## 4.1. Responsabilité

Le serveur local constitue le cœur opérationnel de l'ERP dans chaque restaurant.

Il doit notamment :

- Héberger l'application.
- Exécuter les règles métier.
- Recevoir les commandes.
- Gérer les sessions et les tables.
- Vérifier les permissions.
- Enregistrer les paiements.
- Gérer les mouvements de stock.
- Communiquer avec les appareils du restaurant.
- Gérer les tâches de synchronisation.
- Conserver les données locales.

Les appareils utilisateurs ne doivent pas accéder directement à la base de données.

Ils doivent communiquer avec le serveur par une interface applicative sécurisée.

## 4.2. Ordinateur classique ou mini-PC

L'architecture doit permettre deux modes d'installation :

**Mode A : ordinateur classique**

Un ordinateur compatible peut héberger le serveur local lorsqu'il reste disponible et allumé pendant le service.

**Mode B : mini-PC dédié**

Un mini-PC peut être installé dans le restaurant pour héberger les services ERP.

Le choix dépendra notamment :

- Du nombre d'utilisateurs simultanés.
- Du volume de commandes.
- De la stabilité du matériel.
- De la disponibilité électrique.
- Des besoins d'évolution.
- Du budget du restaurant.

Le logiciel ne doit pas être conçu de manière à imposer un matériel propriétaire.

## 4.3. Disponibilité

Le serveur local doit disposer :

- D'un démarrage automatique des services.
- D'une surveillance de fonctionnement.
- De journaux d'erreurs.
- D'une procédure de redémarrage.
- D'une procédure de sauvegarde.
- D'une protection contre les accès non autorisés.

Un onduleur est recommandé afin de limiter les interruptions brutales.

# 5. APPLICATION UTILISATEUR

## 5.1. Interface

L'ERP doit être accessible depuis les appareils autorisés du restaurant.

Les interfaces doivent être adaptées aux différents usages :

- Caisse.
- Serveurs.
- Cuisine traditionnelle.
- Cuisine moderne.
- Bar.
- Direction.
- Administration.

L'interface doit être utilisable sur ordinateur, tablette et téléphone professionnel selon les besoins.

Le parcours client QR doit être adapté aux téléphones personnels des clients.

## 5.2. Application web

Une application web constitue une piste à étudier pour permettre l'accès depuis différents appareils sans installer un logiciel distinct sur chacun d'eux.

Elle devra être accessible depuis le réseau local du restaurant.

Le navigateur de chaque appareil communiquera avec le serveur local.

Le choix d'une application web ne signifie pas que les données doivent être hébergées uniquement sur Internet.

## 5.3. Séparation des interfaces

Le système doit distinguer :

- L'interface client QR.
- L'interface professionnelle du personnel.
- L'interface de direction.
- L'interface d'administration centrale.

Ces interfaces peuvent partager certains composants, mais elles doivent appliquer des règles d'accès différentes.

Le client ne doit jamais accéder aux fonctions professionnelles ou administratives.

# 6. API ET LOGIQUE MÉTIER

## 6.1. API centrale de l'application

Les appareils utilisateurs doivent communiquer avec le serveur local à travers une API.

L'API constitue le point de passage des opérations.

Elle doit notamment gérer :

- L'authentification.
- Les autorisations.
- Les commandes.
- Les tables et sessions.
- La caisse.
- Les paiements.
- Les stocks.
- Les achats.
- Les rapports.
- Les paramètres.

## 6.2. Validation côté serveur

Toutes les opérations sensibles doivent être vérifiées par le serveur.

Exemples :

- Un utilisateur ne peut pas modifier un prix sans permission.
- Un serveur ne peut pas confirmer un paiement électronique à la place de la caisse s'il ne possède pas ce droit.
- Un client ne peut pas modifier le montant d'une commande.
- Un restaurant ne peut pas consulter les données d'un autre.
- Un utilisateur ne peut pas s'attribuer des permissions supplémentaires.

Une vérification effectuée uniquement dans l'interface ne constitue pas une protection suffisante.

## 6.3. Logique métier

Les règles métier doivent être organisées indépendamment de l'interface.

Par exemple, le calcul d'une addition ne doit pas être dupliqué dans plusieurs écrans.

Une seule logique métier validée doit être utilisée par les différents parcours autorisés.

Les opérations importantes doivent être exécutées de manière cohérente et transactionnelle lorsque cela est nécessaire.

# 7. ORGANISATION MODULAIRE

L'application doit être organisée autour de domaines fonctionnels.

Modules principaux :

- Authentification et utilisateurs.
- Rôles et permissions.
- Établissements.
- Tables et sessions.
- Menu et articles.
- Disponibilités.
- Commandes.
- Production.
- Service.
- Caisse.
- Facturation.
- Paiements.
- Stocks.
- Achats.
- Fournisseurs.
- Dépenses.
- Salaires.
- Rapports.
- Promotions.
- Réclamations.
- Réservations.
- Administration centrale.

Chaque module doit avoir des responsabilités définies.

Les modules doivent communiquer à travers des interfaces et des règles clairement établies.

Une modification d'un module ne doit pas casser arbitrairement les autres.

Il faut éviter de construire une application monolithique désorganisée dans laquelle toutes les fonctionnalités dépendent directement les unes des autres.

Une architecture modulaire au sein d'une application unique est à privilégier pour le MVP, sauf justification technique contraire.

La création de nombreux microservices indépendants n'est pas un objectif du MVP.

# 8. BASE DE DONNÉES

## 8.1. Base locale

Chaque restaurant doit disposer d'un stockage local permettant de conserver ses données opérationnelles.

La base doit prendre en charge :

- Les commandes.
- Les sessions.
- Les paiements.
- Les factures.
- Les utilisateurs.
- Les stocks.
- Les achats.
- Les dépenses.
- Les historiques.
- Les paramètres.

Le choix du moteur de base de données doit tenir compte du fonctionnement local, des accès simultanés, des transactions, de la sauvegarde et de la maintenance.

## 8.2. Intégrité des données

Les données doivent respecter des relations cohérentes.

Le système doit notamment empêcher :

- Une commande sans session valide.
- Un paiement rattaché à une mauvaise addition.
- Une facture incohérente avec les commandes associées.
- Une double déduction de stock.
- Une clôture avec un solde restant.
- Une opération affectée au mauvais établissement.

Les règles d'intégrité doivent être appliquées autant que possible au niveau de la base de données et du serveur.

## 8.3. Historique

Les données financières et opérationnelles importantes ne doivent pas être effacées simplement pour corriger une erreur.

Le système doit conserver les opérations originales et enregistrer les corrections.

Les règles de conservation et d'archivage seront définies dans DATABASE.md.

# 9. GESTION MULTI-ÉTABLISSEMENTS

L'ERP doit pouvoir servir plusieurs restaurants.

Chaque établissement doit être isolé logiquement des autres.

Les données opérationnelles doivent être associées à un identifiant d'établissement.

Les contrôles d'accès doivent vérifier systématiquement cet identifiant.

L'isolation doit être appliquée :

- Dans l'API.
- Dans la logique métier.
- Dans les accès aux données.
- Dans les rapports.
- Dans les tâches de synchronisation.
- Dans l'administration centrale.

Un utilisateur autorisé à gérer un restaurant ne doit pas obtenir automatiquement des droits sur un autre restaurant.

## 9.1. Installation locale par établissement

Chaque établissement doit disposer de son environnement opérationnel local.

Les données locales d'un restaurant ne doivent pas être mélangées avec celles d'un autre.

L'administration centrale doit pouvoir gérer plusieurs installations sans compromettre leur séparation.

## 9.2. Plusieurs restaurants appartenant au même propriétaire

Un propriétaire autorisé peut consulter plusieurs établissements selon son abonnement et ses permissions.

Les données de chaque établissement doivent rester séparées.

Les rapports consolidés éventuels doivent être calculés à partir des données auxquelles le propriétaire est autorisé à accéder.

# 10. CLOUD ET SERVICES DISTANTS

## 10.1. Rôle du cloud

Le cloud complète le fonctionnement local.

Il peut notamment prendre en charge :

- Les sauvegardes externes.
- La synchronisation des données autorisées.
- L'administration centrale.
- La gestion des abonnements.
- La gestion des licences.
- Le suivi des versions.
- Les notifications distantes.
- Les services nécessitant Internet.

Le cloud ne doit pas être le point de passage obligatoire des commandes et paiements locaux.

## 10.2. Indisponibilité du cloud

Si le cloud est indisponible :

- Le restaurant doit continuer son activité locale.
- Les opérations doivent rester enregistrées localement.
- Les synchronisations doivent être mises en attente.
- Les erreurs doivent être journalisées.
- Les données doivent être transmises lorsque le service distant redevient disponible.

Une panne cloud ne doit pas entraîner une perte des commandes locales déjà enregistrées.

# 11. SYNCHRONISATION LOCAL-CLOUD

## 11.1. Principe

La synchronisation doit transmettre les données nécessaires entre l'installation locale et les services distants.

Elle doit fonctionner même après une période prolongée sans Internet.

## 11.2. Fiabilité

Le système doit prévoir :

- Une file d'attente des opérations à synchroniser.
- Des identifiants uniques.
- Des confirmations de réception.
- Des tentatives contrôlées en cas d'échec.
- La détection des doublons.
- La journalisation des erreurs.
- La reprise après interruption.

Une opération ne doit pas être considérée comme synchronisée sans confirmation suffisante.

## 11.3. Gestion des conflits

Les conflits peuvent apparaître lorsque des données sont modifiées à plusieurs endroits.

Le système doit définir des règles spécifiques selon le type de données.

Exemples :

- Les commandes locales ne doivent pas être écrasées par une ancienne copie distante.
- Les paiements validés doivent conserver leur traçabilité.
- Les stocks doivent tenir compte des mouvements réellement enregistrés.
- Les paramètres modifiés simultanément doivent suivre une règle de résolution explicite.

Il ne faut pas utiliser une règle générale du type « la dernière modification gagne » pour toutes les données.

Les opérations financières et les mouvements de stock nécessitent des règles particulièrement strictes.

## 11.4. Autorité des données

Pour le MVP, les opérations quotidiennes d'un restaurant doivent être enregistrées et validées par son installation locale.

Le cloud peut recevoir des copies et des informations de synchronisation, mais ne doit pas écraser arbitrairement les opérations locales.

Les modifications administratives distantes devront être encadrées et synchronisées selon des règles explicites.

# 12. FONCTIONNEMENT DU QR CODE

Le QR code doit permettre au client d'accéder au menu de la table.

L'architecture doit prendre en compte deux situations.

## 12.1. Internet disponible

Le client peut accéder au parcours de commande selon le mode d'accès configuré.

La demande doit être transmise au système opérationnel du restaurant.

## 12.2. Internet indisponible

Le téléphone du client doit pouvoir communiquer avec le système local si les conditions réseau le permettent.

Il faudra donc étudier :

- L'accès au réseau Wi-Fi du restaurant.
- L'adressage du serveur local.
- La résolution de son adresse depuis les téléphones.
- La sécurisation des communications.
- La séparation entre le réseau client et le réseau professionnel.
- Les mécanismes d'accès aux seules fonctions de commande.

Le QR code ne doit jamais donner un accès direct à la base de données ou aux interfaces administratives.

L'accès client doit être limité à la table et à la session autorisée.

Le fonctionnement QR hors Internet constitue une exigence importante à tester sur du matériel réel avant le déploiement.

# 13. RÉSEAU LOCAL ET INFRASTRUCTURE

L'installation doit tenir compte des conditions réelles des restaurants.

L'infrastructure doit prévoir :

- Un réseau local stable.
- Un routeur adapté.
- Une connexion Wi-Fi pour les appareils autorisés.
- Une séparation logique ou physique des réseaux lorsque nécessaire.
- Une adresse locale stable pour le serveur.
- Une protection du serveur contre les accès non autorisés.
- Une alimentation électrique protégée lorsque possible.

Le Wi-Fi destiné aux clients ne doit pas donner accès aux interfaces professionnelles.

Le réseau client ne doit pas pouvoir communiquer librement avec les services internes.

Le matériel réseau exact sera déterminé selon les besoins de chaque établissement.

# 14. SÉCURITÉ ARCHITECTURALE

La sécurité doit être présente à chaque niveau.

## 14.1. Sécurité réseau

- Limiter les ports accessibles.
- Protéger les interfaces administratives.
- Séparer les réseaux selon les usages.
- Éviter l'exposition directe du serveur local à Internet.
- Utiliser des communications chiffrées lorsque nécessaire.
- Contrôler les accès distants.

## 14.2. Sécurité applicative

- Authentification sécurisée.
- Contrôle des permissions côté serveur.
- Validation des données reçues.
- Protection contre les injections.
- Protection contre les attaques XSS et CSRF.
- Protection contre les tentatives répétées de connexion.
- Gestion sécurisée des sessions.
- Journalisation des opérations sensibles.

## 14.3. Sécurité des données

- Contrôle des accès.
- Sauvegardes chiffrées.
- Gestion des secrets.
- Conservation des historiques.
- Isolation des établissements.
- Protection des données sensibles.

Les détails des contrôles seront développés dans SECURITY.md.

# 15. SAUVEGARDES ET RESTAURATION

Le système doit prévoir une stratégie de sauvegarde indépendante de la synchronisation.

Une synchronisation n'est pas une sauvegarde suffisante : une suppression ou une corruption pourrait être reproduite sur plusieurs environnements.

La stratégie doit prévoir :

- Des sauvegardes locales régulières.
- Des sauvegardes externes chiffrées.
- Une politique de rétention.
- Une surveillance des échecs.
- Des tests de restauration.
- Une procédure de reprise après incident.

La fréquence, la durée de conservation et les objectifs de reprise seront définis dans la conception technique détaillée.

# 16. INSTALLATION ET DÉPLOIEMENT

Le système doit être installable dans un restaurant sans imposer une infrastructure complexe.

Le processus devra comprendre :

1. Préparation du matériel.
2. Installation des services nécessaires.
3. Configuration du réseau local.
4. Initialisation de la base de données.
5. Création de l'établissement.
6. Création du compte patron.
7. Configuration des paramètres.
8. Création des premiers utilisateurs.
9. Configuration du menu.
10. Initialisation des stocks.
11. Tests de fonctionnement.
12. Validation avant mise en service.

L'installation doit être reproductible et documentée.

Il faudra éviter les configurations manuelles non documentées.

# 17. MISES À JOUR

Les mises à jour doivent être contrôlées.

Avant une mise à jour importante :

- Vérifier la compatibilité.
- Sauvegarder les données.
- Appliquer les migrations nécessaires.
- Exécuter les tests.
- Vérifier le bon fonctionnement.
- Conserver une procédure de récupération.

Les mises à jour ne doivent pas supprimer les données historiques.

Le retour à une ancienne version du code ne signifie pas que la base de données peut toujours être restaurée automatiquement à son ancien état.

Les migrations doivent donc être conçues avec prudence.

# 18. PERFORMANCE ET CAPACITÉ

L'architecture doit être adaptée à des restaurants de tailles différentes.

Le système doit être testé avec plusieurs utilisateurs simultanés.

Les tests doivent notamment couvrir :

- Plusieurs commandes envoyées en même temps.
- Plusieurs tables actives.
- Plusieurs postes de production.
- Plusieurs paiements.
- Plusieurs utilisateurs connectés.
- Des périodes de forte activité.
- Une interruption puis une reprise de connexion.

Les objectifs chiffrés de performance seront définis après une première estimation des usages et des caractéristiques matérielles.

L'architecture ne doit pas être surdimensionnée inutilement pour le MVP.

# 19. OBSERVABILITÉ ET MAINTENANCE

Le système doit permettre de comprendre rapidement les problèmes techniques.

Il doit prévoir :

- Des journaux applicatifs.
- Des journaux de synchronisation.
- Des erreurs clairement identifiées.
- Un état de santé des services.
- Un suivi de l'espace disque.
- Un suivi des sauvegardes.
- Un suivi de la disponibilité des composants essentiels.

Les journaux ne doivent pas contenir de mots de passe, de secrets ou de données sensibles inutiles.

Les informations de diagnostic doivent être accessibles uniquement aux utilisateurs autorisés.

# 20. TECHNOLOGIES : CHOIX À VALIDER

Aucune technologie ne doit être considérée comme définitivement adoptée sur la seule base de ce document.

Les technologies devront être comparées selon :

- Leur compatibilité avec le fonctionnement local.
- Leur fiabilité.
- Leur sécurité.
- Leur coût.
- Leur facilité de maintenance.
- Leur compatibilité avec le matériel disponible.
- Leur capacité à gérer plusieurs établissements.
- Leur facilité d'évolution.
- La disponibilité de documentation et de compétences.

Les domaines à étudier comprennent :

- Langage et environnement backend.
- Technologie frontend.
- Base de données locale.
- Base de données distante.
- API et communication temps réel.
- Synchronisation.
- Authentification.
- Hébergement cloud.
- Sauvegardes.
- Déploiement local.
- Gestion des mises à jour.

Les outils déjà disponibles dans l'environnement de développement, notamment GitHub, Supabase et Vercel, devront être évalués en fonction de leur rôle réel dans cette architecture.

Leur présence dans l'environnement actuel ne signifie pas qu'ils doivent tous être utilisés dans la version finale.

Aucune table, migration ou configuration de production ne doit être créée dans Supabase avant validation de l'architecture et de la stratégie de données.

# 21. ARCHITECTURE DU MVP ET ÉVOLUTIONS

## 21.1. MVP

La première version doit privilégier :

- Une application modulaire.
- Un serveur local par établissement.
- Une base de données locale adaptée.
- Une interface web accessible sur le réseau local.
- Une API centralisée.
- Une gestion stricte des permissions.
- Une synchronisation contrôlée avec le cloud.
- Des sauvegardes fiables.
- Une installation simple.

## 21.2. Évolutions futures

L'architecture devra permettre d'ajouter progressivement :

- Des intégrations Mobile Money.
- Des notifications avancées.
- Des rapports consolidés multi-établissements.
- Des fonctionnalités de gestion avancée.
- Des outils d'administration supplémentaires.
- Des intégrations avec des services externes.
- Des améliorations de synchronisation.

Ces évolutions ne doivent pas imposer une reconstruction complète du système.

# 22. DÉCISIONS TECHNIQUES À VALIDER AVANT LE DÉVELOPPEMENT

Les points suivants doivent faire l'objet d'une étude et d'une décision explicite :

1. Choix du backend.
2. Choix du frontend.
3. Choix de la base de données locale.
4. Choix de la base de données cloud.
5. Architecture exacte de synchronisation.
6. Mécanisme d'authentification local.
7. Gestion des utilisateurs pendant une coupure Internet.
8. Gestion des sessions et des jetons QR.
9. Architecture réseau du restaurant.
10. Accès des téléphones clients au serveur local.
11. Solution de sauvegarde externe.
12. Procédure d'installation et de mise à jour.
13. Rôle éventuel de Supabase.
14. Rôle éventuel de Vercel.
15. Stratégie de reprise après panne du serveur local.

Aucune de ces décisions ne doit être prise arbitrairement par l'assistant de développement.

# 23. RÈGLES À RESPECTER PAR CLAUDE

Claude doit :

1. Lire ce document avant toute décision d'architecture.
2. Respecter le principe local-first.
3. Ne pas rendre les commandes dépendantes du cloud.
4. Ne pas imposer une architecture uniquement cloud.
5. Ne pas introduire de microservices sans justification et validation.
6. Ne pas connecter directement les appareils utilisateurs à la base de données.
7. Appliquer les permissions côté serveur.
8. Préserver l'isolation des établissements.
9. Prévoir les migrations de base de données.
10. Ne pas modifier une architecture validée sans autorisation.
11. Signaler les difficultés techniques avant de développer une solution qui contredit les exigences.
12. Proposer des tests pour les coupures Internet, les synchronisations et les restaurations.
13. Documenter les décisions techniques retenues.

Si une exigence ne peut pas être respectée avec une technologie envisagée, Claude doit le signaler et présenter les conséquences avant de poursuivre.

---

**Fin du document ARCHITECTURE.md — Version 1.0**