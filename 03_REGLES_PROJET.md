# REGLES_PROJET.md

> Règles techniques et organisationnelles du portfolio. À lire avec `REGLES_DESIGN.md` avant chaque session de travail avec une IA.

## 1. Objectif technique

Construire un portfolio professionnel avec :
- une partie publique ;
- un espace d'administration privé à l'adresse `/admin` ;
- une base de données pour le contenu ;
- un stockage de fichiers pour les images et le CV ;
- une authentification administrateur ;
- un déploiement sur Vercel.

## 2. Stack technique retenue

| Domaine | Technologie | Rôle |
|---|---|---|
| Framework | Next.js App Router | Pages publiques, Admin et routes serveur |
| Langage | TypeScript | Typage et fiabilité |
| Style | Tailwind CSS | Mise en forme conforme aux règles de design |
| Composants | shadcn/ui | Composants d'interface |
| Base de données | Supabase PostgreSQL | Stockage des contenus |
| Authentification | Supabase Auth | Connexion administrateur |
| Fichiers | Supabase Storage | Images de projets et CV PDF |
| Versionnement | Git et GitHub | Historique et sauvegarde du code |
| Hébergement | Vercel | Déploiement du site |
| Outil de génération | Bolt | Assistance au développement par prompts |

Toute modification de la stack doit être justifiée et validée avant implémentation.

## 3. Structure de dossiers cible

La structure exacte peut être adaptée par Bolt selon la version de Next.js et les besoins du projet, mais elle doit rester claire et documentée.

```text
portfolio-abdou-khadre/
├── public/
│   ├── images/
│   └── favicon.ico
├── src/
│   ├── app/
│   │   ├── (public)/
│   │   ├── admin/
│   │   │   ├── login/
│   │   │   └── ...
│   │   ├── projets/
│   │   ├── api/
│   │   ├── layout.tsx
│   │   └── page.tsx
│   ├── components/
│   │   ├── ui/
│   │   ├── layout/
│   │   ├── sections/
│   │   └── admin/
│   ├── lib/
│   │   ├── supabase/
│   │   ├── validations/
│   │   └── utils/
│   ├── types/
│   └── ...
├── docs/
├── .env.example
├── .gitignore
├── README.md
├── REGLES_DESIGN.md
└── REGLES_PROJET.md
```

Ne pas déplacer ou renommer massivement les dossiers sans nécessité et sans expliquer l'impact.

## 4. Conventions de code

- Utiliser TypeScript.
- Utiliser des noms explicites.
- Composants React en PascalCase : `ProjectCard.tsx`.
- Fonctions et variables en camelCase.
- Fichiers utilitaires avec des noms simples et cohérents.
- Préférer des composants courts et réutilisables.
- Éviter la duplication.
- Commentaires en français lorsqu'un commentaire est réellement nécessaire.
- Les textes visibles du site sont en français, sauf fonctionnalité bilingue explicitement décidée.
- Ne pas ajouter de dépendance sans expliquer son utilité.
- Respecter les conventions déjà présentes dans le dépôt.

## 5. Variables d'environnement et secrets

- Aucun mot de passe, clé privée ou secret dans le code source.
- Aucun secret dans les prompts, captures publiques ou commits.
- Utiliser les variables d'environnement locales et les réglages Vercel.
- Fournir un `.env.example` avec les noms des variables et des valeurs fictives ou vides.
- Ne jamais publier le fichier `.env.local`.
- Ne jamais exposer une clé Supabase réservée au serveur dans le navigateur.
- Les variables préfixées `NEXT_PUBLIC_` sont considérées comme publiques.
- En cas de doute, arrêter et vérifier la documentation officielle de la technologie concernée.

## 6. Authentification et autorisations

- Un seul compte administrateur est prévu pour ce projet.
- Utiliser Supabase Auth.
- Protéger toutes les pages et actions `/admin`.
- Un visiteur non connecté ne doit pas accéder aux données ni actions privées.
- Vérifier les autorisations côté serveur et dans les politiques RLS.
- Ne pas considérer la simple dissimulation d'un bouton comme une protection.
- Prévoir une déconnexion fonctionnelle.
- Ne jamais coder un mot de passe administrateur en dur.

## 7. Modèle de données

Tables prévues, à faire valider avant création dans Supabase :

| Table | Données principales |
|---|---|
| `profil` | nom, titre, accroche, photo, à propos, e-mail, WhatsApp, URL du CV |
| `competences` | nom, catégorie, niveau, icône, ordre d'affichage |
| `projets` | titre, descriptions, images, technologies, liens démo/code, statut publié/masqué, ordre |
| `experiences` | intitulé, organisation, dates, description, type expérience/formation |
| `liens_sociaux` | réseau, URL, ordre |
| `messages` | nom, e-mail, message, date, statut lu/non lu |
| `apparence` | couleurs, polices autorisées, mode sombre actif ou non |
| `seo` | titre du site, description, image de partage |

Les noms de colonnes, types, relations, index et contraintes doivent être documentés dans le journal de prompts ou dans une migration SQL versionnée.

## 8. Règles de gestion du contenu

- Seul l'administrateur connecté peut créer, modifier ou supprimer du contenu.
- Le public peut lire uniquement les contenus publiés.
- Un projet masqué ne doit jamais apparaître sur le site public, y compris dans les pages de détail ou résultats de recherche.
- Toute suppression demande une confirmation explicite.
- Les champs obligatoires sont validés côté formulaire et côté serveur.
- Les images acceptées sont limitées à JPG, PNG et WebP, avec une limite de poids définie et vérifiée côté serveur.
- Le formulaire de contact est protégé contre le spam.
- Les messages d'erreur ne doivent pas exposer d'informations techniques sensibles.
- Les URLs et liens externes sont validés.
- Les fichiers CV doivent être des PDF.
- Les contenus doivent être exacts et autorisés à la publication.

## 9. Stockage et fichiers

- Utiliser Supabase Storage pour les images de projets et le CV.
- Définir des règles d'accès adaptées aux fichiers publics et privés.
- Vérifier le type réel du fichier et sa taille côté serveur.
- Générer des noms de fichiers sûrs.
- Ne pas faire confiance uniquement à l'extension du fichier.
- Prévoir une gestion des erreurs d'envoi et un retour utilisateur clair.

## 10. Qualité et accessibilité

- Approche mobile-first.
- Tester téléphone, tablette et ordinateur.
- Utiliser les éléments HTML sémantiques.
- Prévoir des libellés pour les formulaires.
- Prévoir les textes alternatifs des images.
- Assurer une navigation au clavier et un focus visible.
- Respecter `prefers-reduced-motion`.
- Optimiser les images et limiter les scripts inutiles.
- Lancer les vérifications disponibles avant chaque livraison.

## 11. Méthode de travail avec l'IA

Chaque prompt doit contenir :
1. le contexte et l'étape du projet ;
2. la demande de lecture de `REGLES_DESIGN.md` et `REGLES_PROJET.md` ;
3. un seul objectif ;
4. les contraintes ;
5. les critères d'acceptation ;
6. les interdits.

Après chaque tâche :
- examiner les fichiers modifiés ;
- lancer le projet ;
- tester le comportement concerné ;
- demander à l'IA d'expliquer ses changements ;
- corriger les anomalies ;
- effectuer un commit Git lorsque l'étape est validée ;
- consigner le prompt et le résultat dans `JOURNAL_PROMPTS.md`.

## 12. Interdits

L'IA ne doit jamais :
- modifier un autre module que celui demandé ;
- supprimer un fichier ou une donnée sans confirmation ;
- effectuer une migration destructive sans validation ;
- inventer du contenu personnel ;
- contourner l'authentification ou les règles RLS ;
- placer des secrets dans le code ;
- changer la stack ou le design sans autorisation ;
- déclarer un test réussi sans l'avoir réellement exécuté ;
- remplacer une fonctionnalité existante sans expliquer la raison et les conséquences.

## 13. Critères de validation d'une tâche

Une tâche est considérée comme terminée uniquement si :
- le résultat correspond à la demande ;
- les règles de design et de projet sont respectées ;
- aucun module non concerné n'a été modifié ;
- le projet démarre correctement ;
- le comportement demandé a été testé ;
- les erreurs éventuelles sont corrigées ou documentées ;
- le changement est expliqué et consigné.
