# DESIGN_SYSTEM.md
# SYSTÈME DE DESIGN — ERP RESTAURATION

## 1. Objectif

Ce document définit les règles visuelles et ergonomiques communes à toutes les interfaces de l'ERP RESTAURATION.

Il doit garantir :
- Une identité visuelle cohérente.
- Une interface simple et intuitive.
- Une bonne lisibilité.
- Une utilisation rapide pendant le service.
- Une expérience adaptée aux ordinateurs, tablettes et téléphones.
- Une interface accessible aux employés ayant différents niveaux de maîtrise informatique.

La simplicité d'utilisation est une priorité. La complexité technique doit rester invisible pour les utilisateurs.

## 2. Direction visuelle

L'interface doit être :
- Moderne.
- Professionnelle.
- Sobre.
- Chaleureuse.
- Claire.
- Fonctionnelle.
- Peu chargée visuellement.

L'ERP ne doit pas ressembler à un logiciel comptable ancien ni à une application de divertissement.

Les informations importantes doivent être immédiatement visibles.

L'interface doit privilégier les actions simples et directes.

## 3. Identité visuelle générale

L'identité visuelle doit pouvoir convenir à différents types de restaurants :
- Restaurants traditionnels.
- Restaurants modernes.
- Maquis.
- Bars-restaurants.

L'interface centrale de l'ERP doit conserver une identité commune.

La personnalisation propre à chaque établissement pourra être limitée à certains éléments :
- Nom du restaurant.
- Logo.
- Éventuellement une couleur d'accentuation.
- Informations figurant sur les documents imprimés.

La personnalisation ne doit pas modifier les règles fonctionnelles ni nuire à la lisibilité.

## 4. Palette de couleurs

La palette de base doit être sobre et professionnelle.

Direction proposée :

- Couleur principale : bleu nuit ou bleu profond.
- Couleur secondaire : bleu moyen.
- Arrière-plan : gris très clair.
- Surfaces et cartes : blanc.
- Texte principal : gris très foncé.
- Texte secondaire : gris moyen.
- Bordures : gris clair.

Couleurs fonctionnelles :

- Vert : opération réussie, paiement confirmé, commande prête.
- Orange : attention, opération en attente.
- Rouge : erreur, refus, annulation ou situation critique.
- Bleu : information ou action neutre.

Les couleurs ne doivent jamais être le seul moyen de transmettre une information. Elles doivent être accompagnées d'un texte, d'une icône ou d'un état explicite.

Les codes HEX définitifs seront centralisés dans les variables du système de design et pourront être ajustés après les premiers essais.

## 5. Typographie

L'interface doit utiliser une police moderne, lisible et disponible sur les appareils courants.

Une police sans empattement est privilégiée.

Direction proposée :
- Police principale : Inter.
- Police de remplacement : system-ui, sans-serif.

Règles :
- Titres clairement différenciés.
- Texte courant suffisamment grand.
- Montants financiers faciles à lire.
- Libellés courts et compréhensibles.
- Éviter les textes trop petits.
- Éviter les longues instructions dans les écrans opérationnels.

Les montants en FCFA doivent être affichés de manière cohérente, avec des séparateurs de milliers.

Exemple : 45 000 FCFA.

## 6. Hiérarchie visuelle

Chaque écran doit faire ressortir :
1. Le titre et le contexte de la page.
2. Les informations principales.
3. Les actions les plus fréquentes.
4. Les informations secondaires.
5. Les paramètres et actions moins fréquents.

Les actions principales doivent être faciles à identifier.

Les opérations sensibles ne doivent pas être confondues avec les actions ordinaires.

## 7. Composants d'interface

Les composants doivent être réutilisables et cohérents.

### 7.1 Boutons

Prévoir :
- Bouton principal.
- Bouton secondaire.
- Bouton discret.
- Bouton de danger.
- Bouton désactivé.

Règles :
- Libellés explicites.
- Taille adaptée aux écrans tactiles.
- État de chargement visible.
- Désactivation lorsque l'action n'est pas disponible.
- Confirmation pour les actions sensibles.

Exemples :
- Enregistrer.
- Valider le paiement.
- Envoyer la commande.
- Annuler la commande.
- Fermer la session.

### 7.2 Champs de saisie

Les champs doivent comporter :
- Un libellé visible.
- Un format adapté à la donnée.
- Une indication d'erreur compréhensible.
- Une indication lorsque le champ est obligatoire.

Les erreurs doivent expliquer comment corriger le problème.

### 7.3 Cartes

Les cartes servent à regrouper les informations liées.

Exemples :
- Chiffre d'affaires.
- Commandes en attente.
- Tables occupées.
- Stocks faibles.
- Dépenses du jour.

Ne pas multiplier les cartes sans nécessité.

### 7.4 Tableaux

Les tableaux doivent être faciles à lire.

Ils doivent privilégier :
- Des colonnes utiles.
- Des titres compréhensibles.
- Une bonne lisibilité des montants.
- Des états clairement identifiables.
- Des actions accessibles sans surcharger chaque ligne.

Sur mobile, les tableaux doivent s'adapter ou proposer une présentation alternative.

### 7.5 Fenêtres de confirmation

Les fenêtres de confirmation sont réservées aux opérations qui nécessitent réellement une validation.

Exemples :
- Annuler une commande déjà envoyée.
- Corriger une facture.
- Valider une réception de stock.
- Clôturer une session.
- Suspendre un compte utilisateur.

Les messages doivent préciser les conséquences de l'action.

## 8. Navigation

La navigation doit être organisée selon les fonctions et permissions de l'utilisateur.

L'interface peut utiliser :
- Une barre latérale sur ordinateur.
- Une navigation adaptée aux tablettes.
- Une navigation simplifiée sur téléphone.

Les utilisateurs ne doivent voir que les espaces et fonctionnalités auxquels ils sont autorisés à accéder.

Les menus doivent être regroupés par domaine :
- Tableau de bord.
- Caisse.
- Service.
- Production.
- Stocks.
- Gestion.
- Rapports.
- Administration.

L'organisation exacte dépendra du rôle et des modules activés.

## 9. Tableaux de bord par rôle

Chaque utilisateur doit accéder rapidement aux informations utiles à son travail.

### Patron et gérant

Afficher selon les permissions :
- Chiffre d'affaires.
- Ventes.
- Dépenses.
- État des commandes.
- Stocks.
- Alertes.
- Rapports.

Les indicateurs financiers doivent être clairement distingués des paiements effectivement encaissés.

### Caisse

Priorités :
- Commandes.
- Tables et additions.
- Paiements.
- Factures.
- Paiements à vérifier.
- État des sessions.

### Serveur

Priorités :
- Tables.
- Commandes.
- Articles prêts.
- Commandes en cours.
- Demandes d'ajout.
- Informations nécessaires au service.

### Cuisine et bar

Priorités :
- Nouvelles commandes.
- Commandes acceptées.
- Préparation.
- Commandes prêtes.
- Commandes récupérées.

Chaque pôle doit visualiser uniquement les commandes qui le concernent.

### Stocks

Priorités :
- Niveaux de stock.
- Articles faibles ou indisponibles.
- Entrées.
- Sorties.
- Achats.
- Inventaires.

## 10. États visuels

Les états doivent être cohérents dans tout le système.

Exemples :
- Nouveau.
- En attente.
- En cours.
- En préparation.
- Prêt.
- Validé.
- Payé.
- Annulé.
- Refusé.
- Indisponible.

Chaque état doit utiliser un libellé compréhensible et une présentation constante.

Une commande prête ne doit pas être présentée comme une commande servie.

Un paiement déclaré ne doit pas être présenté comme un paiement confirmé.

## 11. Ergonomie pendant le service

L'ERP doit être utilisable rapidement dans un environnement de restaurant.

Règles :
- Limiter le nombre d'étapes pour les actions fréquentes.
- Éviter les formulaires trop longs.
- Mettre les actions courantes à portée de main.
- Prévoir des boutons suffisamment grands.
- Éviter les interactions nécessitant une grande précision.
- Afficher clairement les confirmations et erreurs.
- Éviter les animations inutiles.
- Ne pas perdre les données saisies en cas d'erreur temporaire.
- Prévoir des états de chargement et de connexion.

Les écrans de caisse et de production doivent être particulièrement rapides à comprendre.

## 12. Responsive design

L'ERP doit fonctionner sur :
- Ordinateur.
- Tablette.
- Téléphone.

L'interface ne doit pas simplement réduire la taille des éléments.

Elle doit adapter son organisation au contexte :
- Ordinateur : informations détaillées et navigation latérale.
- Tablette : actions tactiles et affichage simplifié.
- Téléphone : écrans ciblés et navigation compacte.

L'interface publique QR doit être pensée d'abord pour le téléphone.

## 13. Accessibilité

L'interface doit respecter de bonnes pratiques d'accessibilité.

Exigences :
- Contrastes suffisants.
- Textes lisibles.
- Libellés explicites.
- Navigation clavier lorsque possible.
- Indications d'erreur compréhensibles.
- Ne pas transmettre une information uniquement par une couleur.
- Zones tactiles suffisamment grandes.
- Éviter les éléments clignotants ou les animations excessives.

## 14. Impression

Les documents imprimés doivent avoir une présentation claire et professionnelle.

Documents concernés :
- Factures.
- Bons de commande.
- Reçus.
- Rapports.

Ils doivent afficher uniquement les informations nécessaires.

Les formats d'impression devront être compatibles avec les imprimantes retenues lors de l'installation.

Les factures doivent notamment afficher :
- Nom et coordonnées du restaurant.
- Numéro de facture.
- Date et heure.
- Table ou référence de commande si applicable.
- Articles, quantités et prix.
- Total.
- Paiements et solde.
- Serveur responsable lorsque applicable.

Les exigences réglementaires de facturation devront être vérifiées avant la commercialisation.

## 15. Interface publique QR

L'interface client accessible par QR doit être distincte des interfaces professionnelles.

Elle doit être :
- Simple.
- Rapide.
- Adaptée aux téléphones.
- Facile à comprendre.
- Sans création de compte obligatoire.
- Sans accès aux données internes du restaurant.

Le client doit pouvoir :
- Consulter le menu.
- Voir les prix.
- Identifier les articles indisponibles.
- Composer son panier.
- Envoyer sa commande.
- Comprendre si sa commande a été transmise.

Les informations de table et de session doivent être gérées de manière sécurisée.

## 16. Personnalisation par établissement

La personnalisation doit rester maîtrisée.

Chaque restaurant peut disposer de :
- Son nom.
- Son logo.
- Ses informations commerciales.
- Sa couleur d'accentuation dans les limites autorisées.
- Ses documents imprimés personnalisés.

Le système doit conserver une interface commune.

Aucune personnalisation ne doit modifier les règles de sécurité, les permissions ou les règles métier.

## 17. États système et erreurs

L'interface doit clairement informer l'utilisateur lorsque :
- Internet est indisponible.
- Le serveur local est indisponible.
- La synchronisation est en attente.
- Une commande n'a pas été envoyée.
- Une opération est en cours.
- Une action a échoué.
- Une sauvegarde nécessite une vérification.

Ne jamais afficher un message de réussite si l'opération n'a pas été confirmée.

En cas d'erreur, expliquer la situation et indiquer l'action possible lorsque cela est pertinent.

## 18. Cohérence et réutilisation

Les composants visuels doivent être centralisés et réutilisables.

Les couleurs, espacements, tailles, typographies et états doivent être définis dans un système commun.

Une modification globale doit pouvoir être effectuée sans réécrire chaque écran.

Les développeurs ne doivent pas créer des composants visuellement différents pour une même fonction sans justification.

## 19. Validation de l'interface

Chaque nouvel écran doit être vérifié selon les critères suivants :
- Facilité de compréhension.
- Lisibilité.
- Rapidité d'exécution.
- Adaptation aux appareils.
- Cohérence avec les autres écrans.
- Respect des permissions.
- Gestion des erreurs.
- Utilisation en conditions réelles de restaurant.

Les écrans de caisse, service et production doivent être testés avec des utilisateurs représentatifs avant leur validation finale.

## 20. Évolutions futures

Le système de design doit permettre :
- Un mode sombre si son utilité est confirmée.
- Des améliorations de personnalisation.
- De nouveaux composants.
- De nouvelles interfaces.
- Des adaptations pour les futurs modules.

Ces évolutions doivent conserver la cohérence et la simplicité du produit.

## 21. Principe final

L'ERP RESTAURATION doit être puissant dans ses fonctionnalités, mais simple dans son utilisation.

Chaque écran doit aider l'utilisateur à accomplir son travail rapidement, sans confusion et sans surcharge visuelle.

La qualité de l'expérience utilisateur est une exigence commune à tous les établissements et à tous les plans d'abonnement.