# Relais
# RELAIS – Plateforme intelligente de mise en relation entre boutiques

## Présentation du projet

**Relais** est un projet d'intelligence artificielle qui vise à aider les petites boutiques tunisiennes à éviter la perte de ventes lorsqu'un produit est indisponible.

Lorsqu'un client demande un produit qui n'est plus disponible dans une boutique sur Instagram ou Facebook, Relais lui propose, avec son accord, une autre boutique partenaire disposant du produit recherché.

La boutique d'origine peut ainsi recevoir une commission si la vente est réalisée.

Ce projet a été réalisé dans le cadre d'un travail académique en Informatique de Gestion, autour de l'innovation en Marketing Digital.

## Objectifs du projet

- Éviter la perte de clients en cas de rupture de stock.
- Faciliter la mise en relation entre boutiques partenaires.
- Proposer des alternatives adaptées aux besoins des clients.
- Valoriser les dépenses publicitaires déjà réalisées.
- Automatiser la recherche de produits disponibles grâce à l'intelligence artificielle.

## Fonctionnalités principales

1. **Compréhension de la demande :** analyser les messages des clients en dialecte tunisien ou en français et identifier le produit recherché.
2. **Recherche de partenaires :** comparer les boutiques selon la disponibilité, le prix, la proximité et la réputation.
3. **Suivi des ventes :** enregistrer les achats réalisés, calculer les commissions et répartir les montants entre les parties concernées.

## Approche d'intelligence artificielle

Le projet repose sur une combinaison de deux approches :

- **Multi-agents :**
  - Agent qualificateur : comprend la demande, vérifie la rupture de stock et demande l'accord du client.
  - Agent apparieur : recherche la boutique partenaire la plus adaptée.
  - Agent contrôleur : vérifie le stock, le prix et les conditions de commission.

- **RAG (Retrieval-Augmented Generation) :** permet de consulter les catalogues et les documents des boutiques partenaires afin de fournir des informations fiables.

## Données et outils utilisés

- Messages des clients sur Instagram et Facebook.
- Catalogues des produits et informations sur les stocks.
- Prix, proximité, avis et délais des boutiques.
- Contrats et conditions de partenariat.
- Modèle de langage (GPT ou Gemini).
- Système RAG et consultation documentaire.

## Exemple d'utilisation

Une cliente nommée Sarra demande des baskets en pointure 40 à une boutique A, mais cette pointure n'est plus disponible.

Relais détecte la rupture, demande l'accord de Sarra, puis recherche une boutique partenaire B proposant le même modèle à 100 DT.

Après vérification et confirmation de la disponibilité par la boutique B, Sarra peut finaliser son achat.

Si la vente est réalisée, une commission totale de 10 DT est répartie entre la boutique A (8 DT) et Relais (2 DT).

*Les montants présentés sont des hypothèses de modèle économique.*

## Modèle économique envisagé

- Commission totale de 10 % sur chaque vente relayée.
- 8 % pour la boutique d'origine.
- 2 % pour la plateforme Relais.
- Abonnement mensuel de 30 DT.

## Contraintes et enjeux éthiques

- Actualisation régulière des catalogues et des stocks.
- Réduction des coûts liés aux appels aux modèles d'IA.
- Protection des données personnelles des clients.
- Consentement explicite avant le transfert des informations.
- Transparence concernant les commissions et les partenariats.

## Conclusion

Relais propose une nouvelle manière de gérer les ruptures de stock dans le commerce digital. Grâce à l'intelligence artificielle, aux systèmes multi-agents et au RAG, le projet transforme une vente potentiellement perdue en une opportunité commerciale pour plusieurs boutiques, tout en permettant au client de trouver le produit recherché.

---

**Projet académique – Informatique de Gestion**
