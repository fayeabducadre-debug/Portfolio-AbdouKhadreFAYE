# Portfolio — Abdou Khadre FAYE

Portfolio professionnel présentant les activités et réalisations d'Abdou Khadre FAYE en design graphique, UI/UX design et création de contenu audiovisuel.

## Présentation

Ce projet consiste à créer un portfolio public administrable depuis un espace privé. Les contenus du site doivent pouvoir être mis à jour depuis l'Admin sans modification directe du code.

## Projets présentés

1. **JOJ Dakar 2026** — design graphique et communication sportive.
2. **Kàddu** — branding et stratégie de communication.
3. **Rando 360 Articulations** — identité visuelle et communication événementielle.

Les descriptions finales, dates, rôles et médias doivent être vérifiés avant publication.

## Fonctionnalités attendues

### Partie publique
- Présentation / Hero.
- À propos.
- Compétences.
- Liste des projets et pages de détail.
- Expériences et formations.
- Contact.
- Téléchargement du CV.
- Navigation responsive et pied de page.

### Espace Admin
- Connexion sécurisée.
- Gestion du profil et du Hero.
- Gestion du texte À propos.
- Gestion des compétences.
- Gestion des projets et des images.
- Gestion des expériences et formations.
- Gestion des coordonnées et réseaux sociaux.
- Remplacement du CV.
- Gestion des paramètres d'apparence autorisés.
- Gestion du SEO.
- Consultation des messages reçus.

## Stack technique

- Next.js App Router
- TypeScript
- Tailwind CSS
- shadcn/ui
- Supabase PostgreSQL
- Supabase Auth
- Supabase Storage
- Git et GitHub
- Vercel
- Bolt pour l'assistance au développement par prompts

## Installation locale

> Les commandes exactes peuvent être ajustées selon la configuration générée par Bolt. Vérifier les scripts réellement présents dans `package.json`.

### Prérequis

- Node.js dans une version compatible avec la version de Next.js utilisée.
- npm (ou le gestionnaire de paquets réellement retenu).
- Git.
- Un projet Supabase configuré.

### Étapes

```bash
# Cloner le dépôt
git clone [URL_DU_DEPOT_GITHUB]

# Entrer dans le dossier
cd portfolio-abdou-khadre

# Installer les dépendances
npm install

# Créer le fichier d'environnement local
# Copier .env.example vers .env.local puis renseigner les valeurs localement

# Démarrer le serveur de développement
npm run dev
```

Ouvrir ensuite l'adresse locale indiquée par le terminal, généralement `http://localhost:3000`.

## Variables d'environnement

Créer un fichier `.env.local` à partir de `.env.example`.

Exemple de noms de variables à adapter à l'implémentation réelle :

```env
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
```

- Ne jamais renseigner de vraies valeurs dans ce README.
- Ne jamais committer `.env.local`.
- La clé de service Supabase doit rester strictement côté serveur et ne jamais être préfixée par `NEXT_PUBLIC_`.
- Vérifier les noms réellement utilisés par le code.

## Base de données

Les tables prévues sont :
- `profil`
- `competences`
- `projets`
- `experiences`
- `liens_sociaux`
- `messages`
- `apparence`
- `seo`

Les règles RLS doivent réserver l'écriture à l'administrateur et limiter la lecture publique aux contenus destinés à être publiés.

Les migrations SQL et les politiques RLS doivent être conservées et documentées dans le dépôt.

## Utilisation de l'espace Admin

- Accéder à `/admin/login`.
- Se connecter avec le compte administrateur créé dans Supabase Auth.
- Utiliser les modules de gestion pour modifier les contenus.
- Se déconnecter après utilisation.

Ne jamais documenter un mot de passe ou une clé secrète dans ce fichier.

## Déploiement

Le site est prévu pour être déployé sur Vercel depuis le dépôt GitHub.

1. Importer le dépôt dans Vercel.
2. Configurer les variables d'environnement dans les paramètres du projet Vercel.
3. Vérifier les URL autorisées dans la configuration d'authentification Supabase.
4. Déployer.
5. Tester le site public et la connexion Admin en production.

- **URL publique :** [À renseigner après déploiement]
- **Dépôt GitHub :** [À renseigner]

## Tests et qualité

Documenter ici les commandes réellement configurées dans le projet :

```bash
npm run lint
npm run build
```

Lancer Lighthouse sur la version déployée et consigner les scores dans `RAPPORT_LIGHTHOUSE.md`.

## Documentation associée

- `REGLES_DESIGN.md` : identité visuelle et règles d'interface.
- `REGLES_PROJET.md` : stack, architecture, conventions et sécurité.
- `JOURNAL_PROMPTS.md` : prompts, résultats, corrections et vérifications.
- `RAPPORT_SECURITE.md` : tests de sécurité réellement effectués.
- `RAPPORT_LIGHTHOUSE.md` : mesures de qualité et pistes d'amélioration.

## État du projet

- **Statut :** en cours de réalisation.
- **Dernière mise à jour :** [À renseigner]
