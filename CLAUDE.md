# CLAUDE.md — CBD Shop chez le G

Ce fichier donne à Claude Code le contexte nécessaire pour travailler sur ce dépôt. Il doit être lu en entier avant toute modification du projet.

## État actuel du dépôt

Le dépôt s'appelle `j69j480.github.io` (dépôt **GitHub Pages**) et est aujourd'hui quasiment vide : un `README.md` et un fichier HTML sans rapport (`WARSCALE_V2 (1).html`). **Aucun code e-commerce n'existe encore.** Tout reste à construire.

**Point d'architecture important à trancher avec le propriétaire avant de coder :** GitHub Pages ne sert que du contenu statique (pas de serveur, pas de base de données, pas de routes API). Un vrai site e-commerce (panier persistant, paiement Stripe, espace admin, gestion de stock transactionnelle) a besoin d'un backend. Deux options :

1. **Recommandée : Next.js déployé sur Vercel** (ou équivalent), avec ce dépôt GitHub comme source du code et les déploiements pointant vers un domaine personnalisé ou un sous-domaine — `j69j480.github.io` ne sert alors plus le site final.
2. Garder GitHub Pages pour un site "vitrine" statique uniquement, et déporter tout le e-commerce (panier, paiement, admin, base de données) vers un service externe (ex. Snipcart, Shopify headless, etc.) intégré par API/widget.

Tant que ce choix n'est pas validé par l'utilisateur, ne pas supposer qu'il est acquis — le signaler explicitement dans toute réponse qui touche au déploiement.

## Identité du projet

- **Nom** : CBD Shop chez le G
- **Positionnement** : boutique CBD moderne, premium, chaleureuse, rassurante — **surtout pas** de design cliché (feuilles de cannabis omniprésentes, etc.)
- **Cibles** : mobile-first, mais responsive tablette/desktop soigné
- **Logo/favicon** : à remplacer plus tard par les vrais assets du propriétaire — prévoir des emplacements clairement substituables (pas de logo codé en dur dans plusieurs endroits)

## Stack technique recommandée (à valider avec l'utilisateur avant de figer)

- **Next.js + TypeScript + React** — SSR/ISR pour le SEO produit, API routes pour la logique serveur
- **Tailwind CSS** — cohérence visuelle rapide, design system simple à maintenir
- **PostgreSQL + Prisma** — relationnel, adapté aux commandes/stocks/transactions
- **Auth** : solution éprouvée (NextAuth/Auth.js ou équivalent) avec hachage de mot de passe (bcrypt/argon2), jamais de mot de passe en clair
- **Paiement** : Stripe (ou prestataire équivalent) — jamais de données bancaires stockées côté site, webhooks signés et vérifiés côté serveur
- **Stockage images** : service cloud dédié (S3, Cloudinary ou équivalent) — pas de blobs binaires en base sauf justification technique
- **Emails transactionnels** : Resend/SendGrid ou équivalent, déclenchés côté serveur

Toujours expliquer brièvement le "pourquoi" avant d'imposer un choix technique structurant — l'utilisateur n'est pas développeur.

## Modèle de données (entités minimales)

`users`, `admin_users`/rôles, `categories`, `products`, `product_images`, `product_variants`, `inventory`, `carts`, `cart_items`, `orders`, `order_items`, `payments`, `addresses`, `discount_codes`.

Relations à respecter : un produit a plusieurs images et variantes ; une commande a plusieurs lignes (order_items) figeant prix/quantité au moment de l'achat ; le stock se décrémente de façon transactionnelle à la validation de commande (jamais de stock négatif, jamais de double vente).

## Arborescence fonctionnelle

**Client** : Accueil → Boutique (catalogue, recherche, filtres, tri) → Catégorie → Fiche produit (galerie, variantes, produits similaires) → Panier → Checkout (infos client → livraison → récap → paiement → confirmation) → Espace client (compte, historique de commandes).

**Admin** (`/admin`, authentification obligatoire, jamais accessible par simple connaissance de l'URL) : Dashboard (KPIs réels, jamais de fausses statistiques) → Produits → Catégories → Stocks → Commandes (avec statuts : en attente de paiement, payée, en préparation, expédiée, livrée, annulée, remboursée) → Clients → Promotions (codes de réduction) → Contenu (CMS simple : hero, produits mis en avant, catégories, contact) → Paramètres (identité boutique, SEO, livraison, paiement).

## Contraintes légales — CBD / France (critique)

- **Ne jamais** affirmer qu'un produit est légal du simple fait qu'il est au catalogue.
- **Ne jamais** faire de promesse médicale/thérapeutique ("soigne", "traite", "guérit", etc.) — aucun texte marketing de ce type ne doit être généré.
- **Ne jamais inventer** : SIRET, adresse, TVA, certifications, laboratoire, fournisseurs, garanties, conditions de livraison/retour. Utiliser des placeholders explicitement marqués `[À COMPLÉTER PAR LE PROPRIÉTAIRE]`.
- Prévoir les emplacements (pages + structure de données) pour mentions légales, CGV, politique de confidentialité, politique cookies, livraison, remboursement, contact — sans en rédiger le contenu juridique définitif sans validation professionnelle.
- Si une vérification d'âge est nécessaire, ne pas se contenter d'un simple bouton déclaratif présenté comme une mesure de conformité suffisante — signaler le point comme à valider juridiquement.

## Sécurité (non négociable)

Autorisation par rôle sur toutes les routes admin, validation serveur systématique (ne jamais faire confiance aux données venant du navigateur), protections injection/XSS/CSRF, limitation des tentatives de connexion, mots de passe hachés, secrets uniquement en variables d'environnement, validation stricte des uploads (type + taille), vérification des paiements et des webhooks côté serveur uniquement, aucune clé secrète exposée au frontend.

## Conventions de développement

- Code modulaire : séparer UI / logique métier / accès base de données / auth / paiement / stockage / API. Pas de fichier fourre-tout géant.
- Commentaires uniquement quand le "pourquoi" n'est pas évident (contrainte cachée, contournement de bug) — pas de commentaires qui répètent le code.
- Toute fonctionnalité livrée doit réellement fonctionner (persistance réelle, validation réelle, gestion d'erreur réelle) — pas de maquette qui simule un comportement.
- Données de démonstration (5–10 produits, plusieurs catégories/statuts de stock) clairement identifiées comme telles, jamais présentées comme du vrai catalogue.
- `.env.example` à tenir à jour pour toute nouvelle variable d'environnement (DB, auth, paiement, email, stockage images, URL du site) — jamais de secret en clair dans le code.

## Informations encore nécessaires côté propriétaire

Logo, charte de couleurs, adresse, téléphone, email, réseaux sociaux, mentions légales (SIRET, TVA...), catalogue produits réel (photos, prix, descriptions, catégories), politique de livraison, politique de retour, choix définitif d'hébergement/domaine/prestataire de paiement. Ne jamais supposer que l'un de ces éléments est déjà configuré.
