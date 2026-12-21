# VISION DU PROJET — ERP DE RESTAURATION

**Nom du projet :** ERP Restaurant  
**Marché initial :** Côte d'Ivoire  
**Version du document :** 1.0  
**Statut :** Document de référence — conception

## 1. Présentation du projet

Le projet consiste à concevoir un logiciel de gestion intégré spécialisé exclusivement dans le secteur de la restauration.

Il doit permettre aux restaurants de centraliser et de simplifier leurs opérations quotidiennes : gestion des tables, commandes, caisse, facturation, production, stocks, achats, dépenses, personnel et rapports.

Le logiciel doit être conçu pour être commercialisé auprès de plusieurs établissements indépendants, avec une configuration adaptée à chaque restaurant.

## 2. Vision

Créer une solution de gestion fiable, sécurisée, simple à utiliser et adaptée aux réalités opérationnelles des restaurants en Côte d'Ivoire et, à terme, dans d'autres marchés africains.

La solution doit réduire les tâches manuelles, limiter les erreurs, améliorer la circulation des informations et donner aux responsables une meilleure visibilité sur les activités de leur établissement.

## 3. Problèmes auxquels le logiciel doit répondre

Le système doit notamment contribuer à résoudre les difficultés suivantes :

- Commandes enregistrées sur papier et risques d'erreurs ou d'oublis.
- Informations dispersées entre les serveurs, la caisse et les équipes de production.
- Ressaisie des commandes avant facturation.
- Difficulté à connaître l'état des commandes en cuisine et au bar.
- Suivi manuel des stocks et des approvisionnements.
- Manque de visibilité sur les ventes, les dépenses et les encaissements.
- Difficulté à contrôler les opérations réalisées par les employés.
- Dépendance excessive à une connexion Internet stable.

## 4. Clientèle cible

Le logiciel est destiné notamment aux :

- Restaurants traditionnels.
- Restaurants modernes.
- Maquis.
- Bars-restaurants.
- Établissements combinant plusieurs types de restauration.

Le produit doit posséder un socle commun configurable, permettant de s'adapter aux particularités de chaque établissement sans créer une version indépendante du logiciel pour chaque client.

## 5. Principes fondamentaux

### 5.1 Simplicité d'utilisation

Les employés doivent pouvoir effectuer leurs tâches quotidiennes avec des interfaces simples et compréhensibles.

La complexité technique doit être prise en charge par le logiciel, et non imposée au personnel.

### 5.2 Sécurité prioritaire

La sécurité doit être intégrée dès la conception et s'appliquer à tous les établissements et à tous les abonnements.

Les données de chaque restaurant doivent être isolées. Les accès doivent dépendre des rôles et permissions. Les opérations sensibles doivent être contrôlées et tracées.

### 5.3 Centralisation des opérations

Les commandes provenant du QR code, des serveurs et de la caisse doivent rejoindre un système centralisé, sans ressaisie inutile.

Les informations doivent circuler correctement entre les postes concernés.

### 5.4 Adaptation aux réalités locales

Le système doit prendre en compte les moyens de paiement utilisés localement, notamment les espèces, Wave, Orange Money, MTN Mobile Money, Moov Money et les cartes bancaires.

La devise de référence initiale est le franc CFA (XOF).

### 5.5 Fonctionnement malgré les coupures Internet

L'architecture doit permettre au restaurant de continuer à utiliser les fonctions opérationnelles essentielles lorsque la connexion Internet est indisponible, à condition que le réseau local et l'alimentation électrique fonctionnent.

La synchronisation et les sauvegardes à distance seront assurées lorsque la connexion sera disponible.

### 5.6 Évolutivité

Le système doit pouvoir recevoir de nouvelles fonctionnalités sans dégrader celles qui existent déjà.

Les évolutions doivent respecter les données historiques, la compatibilité, les migrations de base de données et les tests de non-régression.

## 6. Fonctionnement commercial

Le logiciel sera proposé sous forme d'abonnements.

Trois formules sont envisagées :

- Essentiel.
- Professionnel.
- Premium.

Les fonctionnalités accessibles dépendront de la formule souscrite et des modules activés pour chaque établissement.

Les détails définitifs des formules, les tarifs et les limites d'utilisation seront définis dans un document commercial distinct.

## 7. Différenciation du service

La proposition commerciale ne repose pas uniquement sur la livraison d'un logiciel.

Elle comprend également un accompagnement humain et technique continu :

- Écouter les besoins des restaurateurs.
- Les accompagner dans la prise en main du système.
- Recueillir leurs retours.
- Corriger les problèmes techniques.
- Étudier les adaptations spécifiques utiles à leur activité.

Les adaptations doivent rester maîtrisées afin de préserver un produit commun et maintenable.

## 8. Stratégie de lancement

Le développement commencera par un produit minimum réellement utilisable (MVP).

Un premier établissement pilote est envisagé : LE GARDEN, situé à Yamoussoukro, en Côte d'Ivoire.

Cet établissement servira de contexte de conception et de test. Son adoption du logiciel n'est pas encore confirmée.

Les enseignements du pilote permettront d'améliorer le produit avant sa commercialisation plus large.

## 9. Organisation du développement

Le développement sera organisé autour de règles strictes :

- Les décisions métier sont définies et validées avant leur implémentation.
- Les documents de référence font autorité.
- Chaque fonctionnalité est développée, testée et validée progressivement.
- Toute ambiguïté métier bloquante doit être signalée avant de coder.
- Aucune modification importante de l'architecture ou des règles métier ne doit être faite sans autorisation.
- Toute évolution doit être documentée et testée.

## 10. Objectif final

Construire un ERP de restauration professionnel, commercialisable, sécurisé, évolutif et adapté aux réalités des établissements ciblés.

Le système doit aider les restaurateurs à mieux gérer leur activité sans rendre leur travail quotidien plus compliqué.