# AGENTS.md : instructions permanentes pour l'IA

Projet : portfolio d'Abdou Khadre FAYE (The top maker), Next.js + TypeScript + Tailwind + shadcn/ui + Supabase.

## Avant TOUTE tâche
1. Lis entièrement REGLES_DESIGN.md (design, couleurs, police, composants, interdits).
2. Lis entièrement REGLES_PROJET.md (stack, structure, sécurité, contenu, interdits).
3. Ne fais qu'une seule tâche à la fois et ne modifie aucun autre module.

## Règles non négociables
- Police unique : Outfit. Couleurs : uniquement celles de REGLES_DESIGN.md.
- Aucun secret dans le code ni dans les messages. Les clés vivent dans .env.local et dans Vercel.
- RLS activée sur toutes les tables. Jamais d'écriture publique. Inscriptions Supabase désactivées.
- Toutes les routes /admin sont protégées côté serveur.
- Validation côté formulaire et côté serveur (Zod).
- Tout texte visible vient de la base de données, en FR et en EN.
- Toute suppression demande une confirmation.
- Aucune dépendance ajoutée sans me prévenir.
- Si une règle te bloque ou si tu hésites, pose la question avant d'agir.

## À la fin de chaque tâche
Explique ce que tu as changé, dans quels fichiers, et comment le tester.
