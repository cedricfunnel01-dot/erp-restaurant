# SECURITY.md
# POLITIQUE DE SÉCURITÉ — ERP RESTAURATION

## 1. Objectif

La sécurité est une exigence fondamentale de l'ERP RESTAURATION.

Elle doit être intégrée dès la conception, le développement, l'installation et l'exploitation du système.

L'objectif est de protéger :
- Les données des établissements.
- Les comptes et informations des employés.
- Les commandes, factures et paiements.
- Les stocks, achats et dépenses.
- Les informations commerciales et financières.
- Les communications entre le système local et le cloud.

Aucun système ne peut garantir une sécurité absolue. Notre objectif est de réduire les risques, détecter les incidents et permettre une reprise fiable après un problème.

## 2. Principes fondamentaux

Les règles suivantes sont obligatoires :

- Sécurité intégrée dès la conception.
- Accès limité au strict nécessaire.
- Chaque utilisateur possède son propre compte.
- Aucune confiance automatique accordée à une requête provenant d'un appareil connecté.
- Vérification des permissions côté serveur.
- Séparation stricte des données entre établissements.
- Traçabilité des opérations sensibles.
- Protection des données pendant leur stockage et leur transmission.
- Sauvegardes régulières et vérification de leur restauration.
- Aucune modification de sécurité importante sans validation et tests.

La simplicité d'utilisation ne doit jamais conduire à supprimer les protections nécessaires.

## 3. Authentification et comptes utilisateurs

Chaque employé doit utiliser un compte individuel.

Exigences :
- Mots de passe stockés sous forme de hachage sécurisé, jamais en clair.
- Utilisation d'un algorithme adapté aux mots de passe, tel qu'Argon2id.
- Protection contre les tentatives répétées de connexion.
- Sessions sécurisées, limitées dans le temps et révocables.
- Déconnexion possible des appareils perdus ou compromis.
- Procédure sécurisée de réinitialisation des mots de passe.
- Authentification multifacteur obligatoire ou fortement exigée pour les comptes administrateurs et les accès sensibles, selon les capacités de l'architecture retenue.

Les comptes suspendus ou désactivés ne doivent plus pouvoir ouvrir de nouvelles sessions.

Les comptes individuels ne doivent jamais être partagés entre employés.

## 4. Gestion des rôles et permissions

Les permissions doivent être vérifiées côté serveur pour chaque opération protégée.

Principes :
- Un utilisateur ne peut effectuer que les opérations autorisées.
- Le gérant agit dans les limites des droits délégués par le patron.
- Les employés ne peuvent pas modifier leurs propres permissions.
- Les utilisateurs ne peuvent pas accéder aux données d'autres établissements.
- Les opérations sensibles doivent nécessiter une autorisation appropriée.
- Toute modification importante des rôles et permissions doit être journalisée.

Les contrôles d'accès doivent s'appliquer aussi bien aux interfaces qu'aux API et aux opérations internes.

Masquer un bouton dans l'interface ne constitue pas une protection suffisante.

## 5. Isolation des établissements

L'ERP est destiné à plusieurs restaurants.

Chaque établissement doit disposer d'un espace de données strictement isolé.

Règles obligatoires :
- Un utilisateur appartient à un ou plusieurs établissements selon les autorisations accordées.
- Chaque donnée doit être associée au bon établissement lorsque cela est nécessaire.
- Les requêtes doivent vérifier le contexte de l'établissement.
- Un utilisateur ne peut pas modifier un identifiant pour accéder aux données d'un autre restaurant.
- Les accès multi-établissements doivent être explicitement autorisés.
- Les tests doivent vérifier les tentatives d'accès croisé.

L'isolation doit être appliquée au niveau de la logique serveur et de la base de données, selon les capacités de la technologie retenue.

Une simple séparation visuelle des restaurants n'est pas suffisante.

## 6. Protection des opérations commerciales et financières

Les opérations suivantes nécessitent des contrôles renforcés :

- Modification des prix.
- Annulation des commandes.
- Modification ou correction des factures.
- Validation des paiements.
- Remboursements et régularisations.
- Sorties de stock.
- Validation des achats et réceptions.
- Modification des dépenses.
- Modification des permissions.
- Clôture des sessions de caisse.

Règles :
- Les montants doivent être recalculés et vérifiés côté serveur.
- Le système ne doit jamais faire confiance aux montants transmis directement par le navigateur.
- Les paiements en attente ne doivent pas être considérés comme encaissés.
- Une opération déjà validée ne doit pas être modifiée silencieusement.
- Les corrections doivent conserver les informations originales et leur historique.
- Les opérations financières doivent être protégées contre les doublons.
- Les validations doivent respecter les permissions de l'utilisateur.

Les paiements Mobile Money automatisés pourront utiliser des intégrations sécurisées lorsqu'elles seront développées. Pour le MVP, les validations manuelles doivent rester traçables.

## 7. Protection des applications et des API

L'application doit être protégée contre les principales vulnérabilités web.

Les mesures comprennent notamment :
- Protection contre les injections SQL.
- Protection contre les attaques XSS.
- Protection contre les attaques CSRF lorsque le mécanisme d'authentification l'exige.
- Validation des données reçues.
- Vérification des autorisations sur chaque opération.
- Protection contre les accès non autorisés aux API.
- Limitation des requêtes abusives.
- Protection contre les manipulations de paramètres et d'identifiants.
- Gestion sécurisée des erreurs sans divulgation d'informations techniques sensibles.
- Utilisation de connexions chiffrées lorsque cela est applicable.

Les bibliothèques et dépendances doivent être maintenues à jour et surveillées.

## 8. Sécurité du système local

L'architecture local-first permet au restaurant de continuer à fonctionner sans connexion Internet lorsque le réseau local et l'alimentation électrique restent disponibles.

Cette architecture nécessite des protections spécifiques.

Exigences :
- Le serveur local doit être accessible uniquement aux appareils autorisés.
- Les services d'administration ne doivent pas être exposés inutilement sur le réseau.
- Les ports réseau inutilisés doivent être fermés.
- Le système d'exploitation doit être maintenu à jour.
- Les accès administrateur doivent être protégés.
- Les appareils professionnels doivent être sécurisés.
- Le routeur et le Wi-Fi doivent être configurés correctement.
- Le Wi-Fi des clients doit être séparé du réseau professionnel.
- Les interfaces d'administration ne doivent pas être accessibles aux clients.
- Les accès physiques au matériel doivent être contrôlés.

Un onduleur est recommandé pour limiter les risques liés aux coupures électriques.

## 9. Sécurité du cloud et synchronisation

Le cloud intervient notamment pour les sauvegardes, la synchronisation, l'administration centrale et les services distants.

Exigences :
- Communications chiffrées.
- Authentification des systèmes qui communiquent.
- Vérification de l'origine et de l'intégrité des données synchronisées.
- Protection contre les doublons de synchronisation.
- Gestion des conflits.
- Journalisation des opérations de synchronisation.
- Gestion sécurisée des identifiants techniques.
- Aucun secret ou mot de passe ne doit être intégré directement dans le code source.

Une interruption Internet ne doit pas rendre inutilisable le fonctionnement local essentiel.

La synchronisation ne doit pas écraser silencieusement des données importantes.

## 10. Protection des QR codes

Les QR codes des tables donnent accès uniquement aux fonctionnalités publiques prévues pour les clients.

Ils ne doivent jamais permettre :
- D'accéder à la caisse.
- De consulter les informations financières.
- De consulter les commandes d'autres tables.
- De modifier les prix.
- D'accéder aux comptes employés.
- D'accéder aux interfaces d'administration.

Les accès QR doivent utiliser un mécanisme sécurisé de rattachement à une table et à une session active.

Les anciennes sessions doivent être bloquées après leur clôture.

## 11. Sauvegardes et restauration

Les données doivent être sauvegardées régulièrement.

Principes :
- Sauvegardes locales et sauvegardes externes lorsque la connexion le permet.
- Sauvegardes chiffrées.
- Protection des sauvegardes contre les accès non autorisés.
- Conservation de plusieurs versions selon une politique définie.
- Vérification régulière de l'intégrité des sauvegardes.
- Tests périodiques de restauration.
- Procédure documentée de reprise après panne.

Une sauvegarde n'est considérée comme fiable que si sa restauration a été testée.

Les objectifs de fréquence de sauvegarde et de délai de reprise seront définis selon les besoins et les capacités de l'installation.

## 12. Journalisation et traçabilité

Le système doit conserver un historique des opérations sensibles.

Informations à enregistrer selon l'opération :
- Identifiant de l'utilisateur.
- Établissement concerné.
- Type d'opération.
- Date et heure.
- Donnée concernée.
- Ancienne et nouvelle valeur lorsque cela est pertinent.
- Résultat de l'opération.
- Origine technique disponible.

Les journaux doivent être protégés contre les modifications non autorisées.

Ils ne doivent pas contenir de mots de passe, de secrets ou de données sensibles inutiles.

Les opérations des administrateurs de notre entreprise doivent également être journalisées.

## 13. Administration centrale et accès de notre entreprise

L'administration centrale permet de gérer les établissements, les abonnements, les licences, les modules et le support.

Les accès aux données des restaurants doivent être strictement limités.

Règles :
- Aucun accès général injustifié aux données clients.
- Accès technique uniquement lorsqu'il est nécessaire.
- Accès limité dans le temps et au périmètre nécessaire.
- Autorisation adaptée au type d'intervention.
- Journalisation des interventions.
- Révocation des accès après intervention.
- Séparation entre les comptes d'administration de notre entreprise et les comptes des restaurants.

Le support technique ne doit jamais servir de moyen de contourner les permissions du restaurant.

## 14. Gestion des incidents

Une procédure doit être prévue pour les incidents de sécurité.

Exemples :
- Compte compromis.
- Accès non autorisé.
- Perte ou vol d'un appareil.
- Fuite de données.
- Logiciel malveillant.
- Corruption de données.
- Échec de synchronisation.
- Indisponibilité du serveur local.
- Sauvegarde inutilisable.

La procédure doit permettre :
1. De détecter et signaler l'incident.
2. De limiter les accès ou systèmes concernés.
3. De préserver les journaux et éléments utiles.
4. D'évaluer les données et services touchés.
5. De corriger la cause.
6. De restaurer le service si nécessaire.
7. D'informer les personnes concernées selon les obligations applicables.
8. De documenter l'incident et les mesures prises.

## 15. Tests de sécurité

Des tests doivent être réalisés :
- Avant la première mise en production.
- Avant les mises à jour importantes.
- Après toute modification touchant l'authentification ou les permissions.
- Après toute modification de l'isolation des établissements.
- Après les changements concernant les paiements et les données financières.
- Lors des audits de sécurité périodiques.

Les tests doivent notamment vérifier :
- Les accès non autorisés.
- Les tentatives d'accès entre établissements.
- Les élévations de privilèges.
- Les manipulations de prix et de paiements.
- Les injections et attaques web courantes.
- La protection des sessions.
- La restauration des sauvegardes.
- Le comportement en cas de perte d'Internet.
- La sécurité du réseau local.

Les vulnérabilités critiques et élevées doivent être corrigées avant le déploiement concerné.

Une faille critique non corrigée peut justifier le blocage de la mise en production.

## 16. Maintenance et mises à jour

Les mises à jour doivent être préparées et contrôlées.

Avant une mise à jour :
- Vérifier la compatibilité.
- Effectuer une sauvegarde.
- Tester la mise à jour dans un environnement adapté.
- Vérifier les migrations de base de données.
- Prévoir une procédure de retour arrière lorsque cela est possible.

Aucune mise à jour ne doit supprimer ou modifier silencieusement l'historique commercial du restaurant.

Les mises à jour de sécurité prioritaires doivent être traitées rapidement, avec les précautions nécessaires.

## 17. Protection des données personnelles

L'ERP peut contenir des informations relatives aux employés, aux clients et aux responsables des établissements.

Nous devons :
- Collecter uniquement les données nécessaires.
- Limiter les accès.
- Définir des durées de conservation adaptées.
- Éviter l'exposition des données personnelles dans les journaux.
- Prévoir des procédures de consultation, correction et suppression lorsque la réglementation le permet.
- Respecter les obligations légales applicables en Côte d'Ivoire et dans les pays où le produit sera commercialisé.

Les obligations réglementaires devront être vérifiées avant la mise en production commerciale.

## 18. Responsabilités et contrôle indépendant

La sécurité ne doit pas reposer uniquement sur le développeur principal.

Nous prévoyons :
- Une vérification régulière des choix techniques.
- Des audits de sécurité.
- Des tests indépendants avant les étapes importantes de commercialisation.
- Le recours à un spécialiste en cybersécurité lorsque les moyens le permettent.
- La possibilité de bloquer un déploiement présentant un risque critique.

Le recours à un spécialiste indépendant sera particulièrement important avant le déploiement chez les premiers clients.

## 19. Règles obligatoires pour le développement

Le développeur doit :
- Lire ce document avant toute tâche touchant à la sécurité.
- Ne jamais désactiver une protection pour faciliter temporairement le développement sans validation.
- Ne jamais exposer de secrets dans le dépôt GitHub.
- Ne jamais utiliser les données réelles d'un restaurant dans les tests sans autorisation et protections adaptées.
- Ajouter des tests pour les nouvelles règles d'accès.
- Signaler toute vulnérabilité découverte.
- Ne pas modifier les mécanismes de sécurité sans justification et validation.
- Documenter les changements importants.

La rapidité de développement ne doit jamais passer avant la protection des données et des opérations commerciales.

## 20. Évolutions futures

La sécurité devra évoluer avec le produit.

Les améliorations futures pourront comprendre :
- Authentification multifacteur généralisée.
- Surveillance avancée des incidents.
- Détection des comportements anormaux.
- Gestion centralisée des appareils.
- Audit de sécurité automatisé.
- Tests d'intrusion périodiques.
- Renforcement des mécanismes de chiffrement et de synchronisation.

Ces évolutions ne doivent pas fragiliser les protections fondamentales du MVP.

## 21. Principe final

La sécurité est une exigence commune à tous les établissements et à tous les abonnements.

Aucun plan commercial ne doit supprimer les protections fondamentales des données, des comptes, des paiements ou des opérations.

L'ERP RESTAURATION doit être conçu pour protéger les restaurants, leurs employés et leurs activités, tout en restant simple à utiliser au quotidien.
