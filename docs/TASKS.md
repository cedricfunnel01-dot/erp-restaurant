# TASKS.md
# PLAN DE DÉVELOPPEMENT — ERP RESTAURATION

## 1. Objectif

Ce document organise les travaux nécessaires à la conception technique, au développement, aux tests et au déploiement de l'ERP RESTAURATION.

Il sert de feuille de route principale pour le développeur.

Ses objectifs :
- Organiser le développement par étapes.
- Définir les priorités.
- Identifier les dépendances entre fonctionnalités.
- Éviter le développement désordonné.
- Permettre une validation progressive.
- Préparer les futures évolutions sans surdimensionner le MVP.
- Faciliter le suivi de l'avancement du projet.

Le développement doit suivre les documents de référence du dossier `docs/`.

## 2. Règles de gestion des tâches

Chaque tâche doit respecter les règles suivantes :

1. Une tâche doit avoir un objectif précis.
2. Les dépendances doivent être respectées.
3. Une seule fonctionnalité principale doit être développée à la fois.
4. Les règles métier ne doivent pas être inventées.
5. Toute ambiguïté bloquante doit être signalée.
6. Les tests prévus doivent être réalisés.
7. Les modifications doivent préserver les fonctionnalités validées.
8. Les changements d'architecture nécessitent une autorisation préalable.
9. Chaque tâche doit être documentée.
10. Une tâche n'est terminée qu'après vérification et validation.

## 3. Priorités

Les priorités sont définies ainsi :

- **P0 — Fondamental :** indispensable au fonctionnement, à la sécurité ou à la stabilité du MVP.
- **P1 — Essentiel :** nécessaire à l'exploitation normale du restaurant.
- **P2 — Important :** améliore la gestion et l'expérience utilisateur.
- **P3 — Évolution :** fonctionnalité prévue pour une version ultérieure.

La sécurité fondamentale ne doit jamais être repoussée à une version future.

## 4. Phase 0 — Finalisation de la conception

Objectif : terminer et vérifier les documents avant le développement.

Tâches :

- [ ] Vérifier `VISION.md`.
- [ ] Vérifier `CATALOGUE_MODULES.md`.
- [ ] Vérifier `CAHIER_DES_CHARGES.md`.
- [ ] Vérifier `USER_ROLES.md`.
- [ ] Vérifier `WORKFLOW.md`.
- [ ] Vérifier `ARCHITECTURE.md`.
- [ ] Vérifier `DATABASE.md`.
- [ ] Vérifier `SECURITY.md`.
- [ ] Vérifier `DESIGN_SYSTEM.md`.
- [ ] Vérifier `TEST_PLAN.md`.
- [ ] Vérifier la cohérence entre les documents.
- [ ] Identifier les décisions métier encore ouvertes.
- [ ] Identifier les décisions techniques encore ouvertes.
- [ ] Finaliser `EVOLUTIVITE_ET_COMPATIBILITE.md`.
- [ ] Finaliser `CLAUDE_INSTRUCTIONS.md`.
- [ ] Valider la version initiale du dossier de référence.

Critère de validation : aucun document fondamental ne présente de contradiction bloquante et les décisions nécessaires au MVP sont identifiées.

## 5. Phase 1 — Préparation technique

Priorité : P0.

Objectif : préparer une base technique propre, sécurisée et maintenable.

Tâches :

- [ ] Examiner l'environnement de développement.
- [ ] Choisir et valider la stack technique.
- [ ] Valider la stratégie local-first.
- [ ] Valider les technologies du serveur local.
- [ ] Valider la technologie de base de données.
- [ ] Définir la stratégie de synchronisation cloud.
- [ ] Définir les environnements de développement, test et production.
- [ ] Préparer le dépôt GitHub.
- [ ] Définir les conventions de code.
- [ ] Définir la gestion des variables d'environnement et secrets.
- [ ] Préparer les outils de tests.
- [ ] Préparer les mécanismes de journalisation.
- [ ] Préparer la stratégie de sauvegarde et restauration.
- [ ] Mettre en place la structure initiale du projet.

Critère de validation : le projet peut être lancé dans l'environnement de développement, les tests de base fonctionnent et aucune donnée sensible n'est exposée.

## 6. Phase 2 — Fondations de sécurité et de données

Priorité : P0.

Objectif : construire les protections et structures communes avant les modules métier.

Tâches :

- [ ] Créer le modèle de données initial.
- [ ] Mettre en place les migrations de base de données.
- [ ] Mettre en place l'isolation des établissements.
- [ ] Mettre en place l'authentification.
- [ ] Mettre en place les sessions sécurisées.
- [ ] Mettre en place les rôles et permissions.
- [ ] Mettre en place les journaux d'activité.
- [ ] Mettre en place les validations côté serveur.
- [ ] Mettre en place la gestion sécurisée des erreurs.
- [ ] Mettre en place les premières sauvegardes.
- [ ] Tester la restauration.
- [ ] Tester les accès non autorisés.
- [ ] Vérifier la séparation des données entre établissements.

Critère de validation : les utilisateurs, établissements et permissions sont correctement protégés et les données peuvent être sauvegardées et restaurées.

## 7. Phase 3 — Gestion de l'établissement et des paramètres

Priorité : P0/P1.

Objectif : permettre de configurer un restaurant avant son exploitation.

Tâches :

- [ ] Créer la fiche établissement.
- [ ] Configurer les informations commerciales.
- [ ] Configurer les zones et tables.
- [ ] Créer et gérer les utilisateurs.
- [ ] Attribuer les rôles.
- [ ] Configurer les permissions.
- [ ] Configurer les pôles de production.
- [ ] Configurer les moyens de paiement.
- [ ] Configurer les paramètres généraux.
- [ ] Activer ou désactiver les modules autorisés.

Critère de validation : un établissement peut être configuré sans intervention directe dans le code.

## 8. Phase 4 — Menu et disponibilités

Priorité : P1.

Objectif : permettre au restaurant de gérer son offre.

Tâches :

- [ ] Créer les catégories.
- [ ] Créer les produits.
- [ ] Gérer les descriptions et photos.
- [ ] Gérer les prix.
- [ ] Affecter les produits aux pôles.
- [ ] Gérer les unités de vente.
- [ ] Gérer les périodes de disponibilité.
- [ ] Permettre aux responsables de modifier la disponibilité de leur pôle.
- [ ] Afficher les articles indisponibles.
- [ ] Bloquer l'envoi des articles devenus indisponibles.
- [ ] Conserver le panier lorsque l'envoi est bloqué.
- [ ] Conserver l'historique des modifications de prix.

Critère de validation : le menu et les disponibilités sont gérés correctement, avec respect des permissions.

## 9. Phase 5 — Tables, sessions et commandes

Priorité : P0/P1.

Objectif : construire le cœur opérationnel de l'ERP.

Tâches :

- [ ] Gérer les tables et leurs états.
- [ ] Ouvrir et fermer les sessions.
- [ ] Gérer le serveur responsable.
- [ ] Permettre l'assistance par d'autres serveurs.
- [ ] Enregistrer les commandes manuelles.
- [ ] Permettre à la caisse d'enregistrer des commandes.
- [ ] Gérer les commandes QR.
- [ ] Ajouter des articles à une session existante.
- [ ] Centraliser les commandes d'une même table.
- [ ] Identifier l'origine de chaque commande.
- [ ] Protéger les commandes contre les doublons.
- [ ] Gérer les modifications autorisées.
- [ ] Gérer les annulations avec traçabilité.
- [ ] Bloquer les anciennes sessions QR.

Critère de validation : plusieurs canaux de commande peuvent alimenter correctement une même session sans perte ni duplication.

## 10. Phase 6 — Production et service

Priorité : P1.

Objectif : transmettre les commandes aux bons postes et suivre leur réalisation.

Tâches :

- [ ] Router les articles vers le bon pôle.
- [ ] Afficher les nouvelles commandes.
- [ ] Permettre l'acceptation des commandes.
- [ ] Gérer l'état en préparation.
- [ ] Gérer l'état prêt.
- [ ] Gérer la récupération par le serveur.
- [ ] Distinguer prêt et servi.
- [ ] Afficher les commandes prêtes aux serveurs.
- [ ] Préparer l'impression des bons.
- [ ] Tester le fonctionnement simultané des pôles.

Critère de validation : chaque pôle reçoit uniquement les articles qui le concernent et les états sont correctement suivis.

## 11. Phase 7 — Caisse, paiements et facturation

Priorité : P0/P1.

Objectif : sécuriser l'encaissement et la gestion des additions.

Tâches :

- [ ] Construire le tableau de bord caisse.
- [ ] Recevoir automatiquement les commandes.
- [ ] Calculer les additions.
- [ ] Gérer les paiements en espèces.
- [ ] Gérer les paiements par Wave.
- [ ] Gérer les paiements par Orange Money.
- [ ] Gérer les paiements par MTN Money.
- [ ] Gérer les paiements par Moov Money.
- [ ] Prévoir les paiements par carte lorsque disponibles.
- [ ] Gérer les paiements partiels.
- [ ] Gérer les paiements combinés.
- [ ] Gérer les paiements en attente de vérification.
- [ ] Permettre à la caisse de confirmer les paiements.
- [ ] Générer les factures.
- [ ] Imprimer les factures.
- [ ] Gérer les corrections avec historique.
- [ ] Gérer les régularisations.
- [ ] Vérifier les conditions de clôture des sessions.

Critère de validation : les additions, paiements, soldes et factures sont cohérents et traçables.

## 12. Phase 8 — Stocks, achats et dépenses

Priorité : P1/P2.

Objectif : fournir un suivi opérationnel des ressources du restaurant.

Tâches :

- [ ] Créer les articles de stock.
- [ ] Gérer les unités.
- [ ] Affecter les stocks aux pôles.
- [ ] Enregistrer les achats.
- [ ] Valider les réceptions.
- [ ] Mettre à jour les stocks après réception.
- [ ] Déduire les ventes selon les règles prévues.
- [ ] Gérer les pertes.
- [ ] Gérer les offerts.
- [ ] Gérer les casses.
- [ ] Gérer les repas du personnel.
- [ ] Gérer les inventaires.
- [ ] Gérer les écarts justifiés.
- [ ] Créer les fiches fournisseurs.
- [ ] Gérer les dépenses.
- [ ] Gérer les salaires et paiements partiels.
- [ ] Conserver l'historique des mouvements.

Critère de validation : les entrées et sorties de stock sont traçables et les opérations financières sont protégées.

## 13. Phase 9 — Rapports et tableaux de bord

Priorité : P1/P2.

Objectif : donner aux responsables une vision fiable de l'activité.

Tâches :

- [ ] Tableau de bord patron.
- [ ] Tableau de bord gérant.
- [ ] Indicateurs de chiffre d'affaires.
- [ ] Rapports de ventes.
- [ ] Rapports par produit.
- [ ] Rapports par pôle.
- [ ] Rapports d'encaissements.
- [ ] Rapports des paiements en attente.
- [ ] Rapports des dépenses.
- [ ] Rapports des achats.
- [ ] Rapports de stocks.
- [ ] Rapports de pertes.
- [ ] Rapports de salaires selon permissions.
- [ ] Export PDF.
- [ ] Export Excel.

Critère de validation : les rapports correspondent aux données sources et distinguent correctement chiffre d'affaires et encaissements.

## 14. Phase 10 — Interface QR client

Priorité : P1.

Objectif : permettre aux clients de consulter le menu et de commander depuis leur téléphone.

Tâches :

- [ ] Créer l'interface publique.
- [ ] Générer les QR codes des tables.
- [ ] Associer chaque QR à une table.
- [ ] Identifier la session active.
- [ ] Afficher le menu.
- [ ] Afficher les disponibilités.
- [ ] Gérer le panier.
- [ ] Envoyer une commande.
- [ ] Confirmer la réception de la commande.
- [ ] Permettre les commandes additionnelles.
- [ ] Gérer les erreurs de connexion.
- [ ] Tester les anciennes sessions et les accès non autorisés.

Critère de validation : un client peut commander sans compte ni application, et sa commande arrive correctement dans le système local.

## 15. Phase 11 — Fonctionnement local-first et synchronisation

Priorité : P0.

Objectif : garantir la continuité du fonctionnement local et la synchronisation contrôlée.

Tâches :

- [ ] Finaliser le serveur local.
- [ ] Finaliser la communication sur réseau local.
- [ ] Mettre en place la file de synchronisation.
- [ ] Mettre en place l'identification unique des opérations.
- [ ] Gérer les doublons.
- [ ] Gérer les conflits.
- [ ] Reprendre la synchronisation après interruption.
- [ ] Surveiller les erreurs de synchronisation.
- [ ] Tester les coupures Internet.
- [ ] Tester les redémarrages.
- [ ] Vérifier les sauvegardes locales et externes.

Critère de validation : les fonctions locales essentielles continuent de fonctionner sans Internet et la synchronisation reprend sans perte ni duplication.

## 16. Phase 12 — Administration centrale et abonnements

Priorité : P1/P2.

Objectif : permettre à notre entreprise de gérer commercialement et techniquement les établissements.

Tâches :

- [ ] Créer l'administration centrale.
- [ ] Gérer les établissements.
- [ ] Gérer les abonnements.
- [ ] Gérer les échéances.
- [ ] Gérer les licences.
- [ ] Gérer les plans commerciaux.
- [ ] Gérer les modules autorisés.
- [ ] Gérer les versions.
- [ ] Gérer les mises à jour.
- [ ] Gérer les demandes de support.
- [ ] Journaliser les interventions.
- [ ] Limiter les accès techniques aux données.

Critère de validation : notre entreprise peut gérer les établissements sans compromettre leur autonomie ni leur isolation.

## 17. Phase 13 — Tests complets et préparation du pilote

Priorité : P0.

Objectif : préparer une version suffisamment fiable pour un premier restaurant pilote.

Tâches :

- [ ] Exécuter les tests unitaires.
- [ ] Exécuter les tests d'intégration.
- [ ] Exécuter les tests fonctionnels.
- [ ] Exécuter les tests de sécurité.
- [ ] Exécuter les tests de non-régression.
- [ ] Exécuter les tests de performance.
- [ ] Tester les équipements.
- [ ] Tester les impressions.
- [ ] Tester les sauvegardes et restaurations.
- [ ] Tester le fonctionnement sans Internet.
- [ ] Corriger les anomalies critiques et élevées.
- [ ] Préparer la procédure d'installation.
- [ ] Préparer la procédure de formation.
- [ ] Préparer la procédure de support.
- [ ] Préparer le plan de retour arrière.

Critère de validation : la version pilote satisfait les critères de mise en production définis dans `TEST_PLAN.md`.

## 18. Phase 14 — Installation et accompagnement du pilote

Priorité : P0.

Objectif : installer le système dans le premier établissement volontaire et observer son utilisation réelle.

Tâches :

- [ ] Confirmer l'accord du restaurant pilote.
- [ ] Recueillir les informations de l'établissement.
- [ ] Vérifier les équipements.
- [ ] Préparer l'installation.
- [ ] Installer le système.
- [ ] Configurer le restaurant.
- [ ] Importer et vérifier le menu.
- [ ] Créer les comptes.
- [ ] Former les employés.
- [ ] Tester les opérations sur place.
- [ ] Démarrer progressivement l'exploitation.
- [ ] Accompagner le personnel.
- [ ] Recueillir les retours.
- [ ] Documenter les problèmes.
- [ ] Valider les corrections.
- [ ] Évaluer le résultat du pilote.

Critère de validation : le restaurant utilise le système dans les conditions convenues et les retours sont documentés.

## 19. Fonctionnalités reportées après le MVP

Ces fonctionnalités ne doivent pas retarder la première version opérationnelle :

- [ ] Intégrations automatiques Mobile Money.
- [ ] Comptabilité avancée.
- [ ] Gestion RH complète.
- [ ] Fidélisation avancée.
- [ ] Application mobile native.
- [ ] Gestion avancée des réservations.
- [ ] Commandes externes intégrées automatiquement.
- [ ] Calcul détaillé des coûts de revient par recette.
- [ ] Analyses prédictives.
- [ ] Automatisations avancées.
- [ ] Surveillance de sécurité avancée.

Leur développement devra faire l'objet d'une décision et d'une planification séparées.

## 20. Suivi de l'avancement

Chaque tâche doit avoir un état :

- À faire.
- En cours.
- En attente de décision.
- En test.
- À corriger.
- Validée.

Une tâche ne doit pas être marquée comme validée sans preuve de test et accord du responsable du projet.

Le suivi doit rester synchronisé avec l'état réel du dépôt et du logiciel.

## 21. Règles de travail avec Claude

Claude doit respecter les règles suivantes :

1. Lire les documents de référence avant toute tâche.
2. Identifier la phase et la tâche en cours.
3. Examiner le code existant avant toute modification.
4. Présenter un plan d'action court avant une modification importante.
5. Ne pas développer plusieurs fonctionnalités principales simultanément.
6. Ne pas inventer de règles métier.
7. Ne pas modifier l'architecture sans autorisation.
8. Ne pas supprimer ou contourner les tests.
9. Exécuter les tests applicables.
10. Signaler les problèmes et décisions manquantes.
11. Expliquer les fichiers modifiés.
12. Présenter les résultats des tests.
13. Attendre la validation avant de passer à une tâche importante suivante.

Claude doit privilégier des modifications limitées, compréhensibles et réversibles.

## 22. Gestion des changements de périmètre

Toute nouvelle demande doit être évaluée avant son intégration.

Il faut vérifier :
- Son utilité pour les restaurants.
- Sa priorité.
- Son coût de développement.
- Son impact sur l'architecture.
- Son impact sur la base de données.
- Son impact sur la sécurité.
- Son impact sur les fonctionnalités existantes.
- Son effet sur le calendrier du MVP.

Une nouvelle demande ne doit pas être ajoutée automatiquement au MVP.

## 23. Principe final

Le développement de l'ERP RESTAURATION doit progresser de manière structurée.

Chaque phase repose sur les fondations validées de la précédente.

La priorité est de livrer un MVP réellement utilisable, fiable et sécurisé, puis de l'améliorer progressivement à partir des besoins observés dans les restaurants.

Le développement doit rester maîtrisé : aucune précipitation ne justifie de sacrifier la qualité, la sécurité ou la cohérence du produit.